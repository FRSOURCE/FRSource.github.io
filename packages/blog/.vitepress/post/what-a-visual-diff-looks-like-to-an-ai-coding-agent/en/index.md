---
description: >-
    A red-blob diff image is an interface built for human eyes. Here is what an
    AI coding agent actually receives from a visual check, what that costs, and
    what happened when I gave one a description of the change instead of pictures.
head:
    - - meta
      - name: keywords
        content: >-
            AI coding agents, visual regression testing, screenshots, tokens,
            structured output, Claude Code, Cursor, Pixsame
image:
    src: /post/what-a-visual-diff-looks-like-to-an-ai-coding-agent/splash.webp
    alt: 'Title card: "What a visual diff looks like to an AI coding agent"'
author: frs
---

# What a visual diff looks like to an AI coding agent

Your coding agent just changed a CSS file. Your visual test suite runs and fails. The agent is told: "3 screenshots differ", and handed three PNG files.

What happens next is the topic of this post. The interface we built for humans, the red-blob diff, is a poor fit for agents, and it is worth understanding why before you wire visual tests into an agent loop.

## What you see vs. what an agent gets

When a human opens a diff image, their visual system does a lot of free work. We see the red area, glance at the baseline and recognize "oh, the button moved" or "that's just the date". It takes a second.

An agent gets something different:

1. Text on the terminal. Typically a test name, a message such as "screenshot comparison failed: N pixels differ" and some file paths.
2. Optionally, images. If the agent opens the PNGs, a vision model turns each of them into tokens.

Those two channels have opposite problems.

### The text channel is too thin

"1,204 pixels differ (ratio 0.01)" says how much, but not what or where. Is it one big thing or a thousand small ones? Is it the component the agent just edited, or a neighbor that shifted because of it? There is no way to tell without looking at the images.

### The image channel works, but it is not free

Let's be fair to screenshots: they are good. In a benchmark I will get to below, Claude Sonnet 5.5 running in Claude Code found 94% of the changes by comparing two screenshots. But that other 6% is not random. Of ten pages where I changed only the line height, it spotted the change on one. It also missed some padding and letter spacing changes, which is a problem, because subtle changes are exactly what visual tests exist to catch.

And there is the price. Claude Code adds about 6,900 tokens of its own instructions to every call. On top of that, a pair of screenshots (before and after, 1280x800) cost about 3,000 tokens per check. A failed visual test usually brings a third image, the diff overlay, and that overlay is made for humans: the red highlight sits on top of the pixels that matter and says nothing about the kind of change.

## The guessing problem

When the output is thin or expensive, the agent guesses. A few failure modes you may recognize:

- It fixes the test instead of the UI. The agent sees a failure and updates the baselines, because that is the shortest path to green. Sometimes that is right. Sometimes it just approved a regression.
- It blames the wrong cause. The agent changed `.card` padding, the failing screenshot also shows a footer 8px lower, and the agent "fixes" the footer.
- It loops. It tweaks CSS, reruns, gets another vague failure, tweaks again.

None of these means the model is bad. It was given a human-shaped output with the useful part missing.

## What an agent-shaped diff contains

If we design the output for the reader that is going to act on it, the list is short:

1. What kind of change it is: text changed, color changed, element moved, added, removed or resized. Not "pixels differ".
2. Which element, so the agent can map it to a component or a selector instead of staring at an image.
3. How big: a button that is 4px wider is a different story from a section that is half a viewport lower.
4. Whether anything changed that was not supposed to change.
5. Pictures only when the text is not enough.

Here is what that looks like in `pixsame snap`, a command I added to [Pixsame](https://pixsame.com/agents/) for exactly this. You run it against a page before you start editing, and again after:

```bash
npx pixsame snap http://localhost:3000/cart   # before the edit: saves the first capture
# ...edit...
npx pixsame snap http://localhost:3000/cart   # after: says what is different
```

```
http://localhost:3000/cart at 1280x800: 2 changes since the first capture on commit 25b0fb7:
  - button.checkout "Checkout": border-radius 8px → 4px, padding 12px → 16px; resized 80.3x39 → 88.3x47
  - 1 element moved down by 8 px: p "Total: 24.99"
```

Every line is one fact: the element, the property, both values. The padding change made the button bigger, and the paragraph below moved down because of it, which is visible without opening a single image. For the cases where the layout cannot explain a change (a canvas, a picture), `snap` writes a small before and after crop and prints the paths, so the agent can look at two tiny images instead of two full screenshots.

It is not a test, so there is no baseline to approve. Both captures come from the same browser on the same machine, and each one is taken twice, so whatever differs between the two (a clock, a carousel) is left out and reported as left out.

## Did the agent change anything else?

The part I like most is `--only`. You tell the command which element you meant to change:

```bash
npx pixsame snap http://localhost:3000/cart --only '.checkout-button'
```

```
http://localhost:3000/cart at 1280x800: 3 changes since the first capture on commit 25b0fb7, 1 of them NOT on .checkout-button:
  - OUTSIDE: text changed on h1: "Cart" → "Basket"
  - button.checkout "Checkout": border-radius 8px → 4px, padding 12px → 16px; resized 80.3x39 → 88.3x47
  - 1 element moved down by 8 px: p "Total: 24.99"
```

Anything that is neither on that element nor caused by it is marked `OUTSIDE:`, printed first, and makes the command exit with 1. That is the exact situation where the agent changed a heading while styling a button, and a pixel count would never tell you. Exit code 1 is something an agent loop can act on without reading a word.

## Does it work?

I measured it, with all the usual caveats. The benchmark has ten small pages I wrote, 29 kinds of single-property CSS changes (290 changed pages) and 30 unchanged ones. The agent gets the same task each time: list every visual difference. Only the material differs:

| What the agent was given | Changes found | Cost per answer |
| ------------------------ | ------------- | --------------- |
| Two screenshots          | 94%           | $0.0158         |
| `pixsame snap` output    | 99%           | $0.0049         |

The numbers are for Claude Sonnet 5.5 in Claude Code. Without the fixed overhead of the agent, the output of `snap` costs about 180 input tokens, against about 3,000 for two screenshots. On the line height change, the agent found 1 of 10 from screenshots and 10 of 10 from `snap`. On unchanged pages nobody invented a difference. Gemini 4 Carbon got 92% from screenshots and 100% from `snap`, through its API and not inside an agent, so only that percentage compares.

Before you quote these anywhere, here is what they do not show:

- It is two models and one kind of change, a single CSS property on a single element. A real change touches several.
- The pages are small (40 to 80 elements), and I wrote both the pages and the tool. I changed `snap` after the first run (it found 77% back then), then tested it three times on pages it had not seen. Only the last set counts as a result.
- On DiffSpot, a benchmark of real pages I did not write, there are no pages to run `snap` on, only screenshots. There, Pixsame's pixel comparison alone took Claude from 88% to 94%.

The pages, the changes, the harness and the raw answers are in [the benchmark folder](https://github.com/pixsame/pixsame/blob/main/benchmark/README.md), so you can run it again or break it.

## Three rules for wiring visual checks into an agent loop

Regardless of the tool you use:

1. Text first, images last. Give the agent a compact summary and let it ask for pixels only when the summary is ambiguous.
2. Never let it approve silently. A baseline update is a decision. Have the agent say what changed and why that is intended, and keep a human or a clear policy in the loop.
3. Make the environment deterministic first. An agent chasing flaky failures burns tokens on noise. See [Screenshot tests aren't flaky, your environment is](/post/screenshot-tests-arent-flaky-your-environment-is/).

## Wiring it into Claude Code

`npx pixsame init` copies a skill called `pixsame-verify` into `.claude/skills`. It teaches the agent the loop above: capture before editing, edit, capture again with `--only`, fix what is marked `OUTSIDE:`, and paste `pixsame snap --report` into the pull request. Skills follow the Agent Skills format, so other agents can read them too if you point `--skills-dir` at the right folder.

With `--hook`, it also adds a Stop hook. When the agent is about to finish, and a page it captured has changed in a way nobody has looked at yet, it gets held back once and is shown the changes. It never traps the agent: no captures, a dead dev server or a page that will not open all let it finish.

## Takeaway

The red blob was a great interface for the human at the end of the pipeline. An agent needs a different one: a sentence, an element, a property and two values, with pixels kept for the cases that really need them.
