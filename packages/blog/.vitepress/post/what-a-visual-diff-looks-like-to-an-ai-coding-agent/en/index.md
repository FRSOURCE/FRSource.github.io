---
description: >-
    A red-blob diff image is an interface built for human eyes. Here is what an
    AI coding agent actually receives from a visual test, why that is expensive
    and vague, and what a better output looks like.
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

# What a Visual Diff Looks Like to an AI Coding Agent

Your coding agent just changed a CSS file. Your visual test suite runs and fails. The agent is told: "3 screenshots differ", and handed three PNG files.

What happens next is the topic of this post. Spoiler: the interface we built for humans, the red-blob diff, is a poor fit for agents, and it is worth understanding why before you wire visual tests into an agent loop.

## What You See vs. What an Agent Gets

When a human opens a diff image, their visual system does a lot of free work. We see the red area, we glance at the baseline, we recognize "oh, the button moved" or "that's just the date". It takes a second.

An agent gets something different:

1. **Text on the terminal.** Typically a test name, a failure message such as "screenshot comparison failed: N pixels differ", and some file paths.
2. **Optionally, images.** If the agent is able and willing to open the PNGs, each one is turned into tokens by a vision model.

Those two channels have opposite problems.

### The Text Channel Is Too Thin

"1,204 pixels differ (ratio 0.01)" says _how much_, but not _what_ or _where_. Is it one big thing or a thousand small things? Is it the component the agent just edited, or a neighbor that shifted because of it? The agent has no way to tell without looking at the images.

### The Image Channel Is Expensive and Vague

Opening the images fixes the missing "what", at a price:

- **Tokens.** Images cost tokens, the cost depends on the model and on the image size, and a failed test usually means at least two images (expected, actual) plus the diff overlay. A page-sized screenshot times three, times every failing test, adds up inside a loop that may run many times per task. <!-- TODO(pixsame): add real token counts measured on a specific model and image size. Do not use a number from memory; see backlog ideas #66, #67, #81. -->
- **Vagueness.** Vision models are good at describing what an image contains and noticeably less reliable at spotting a small difference between two near-identical images. Subtle changes (a few pixels of shift, a slightly different shade) are exactly what visual tests exist to catch. <!-- TODO(pixsame): back this with a measured example rather than a general claim before publishing. -->
- **The overlay is made for humans.** A red highlight on top of a screenshot hides the pixels that matter, and says nothing about the kind of change.

So agents tend to do one of two things: skim the text and guess, or spend a lot of tokens to look at pictures and still guess.

## The Guessing Problem

Guessing is where the real damage is. A few failure modes you may recognize:

- **"Fix" the test, not the UI.** The agent sees a failure and updates the baselines, because that is the shortest path to green. Sometimes that is right. Sometimes it just approved a regression.
- **Wrong cause.** The agent changed `.card` padding, the failing screenshot also shows a footer 8px lower, and the agent "fixes" the footer.
- **Loop without progress.** It tweaks CSS, reruns, gets another vague failure, tweaks again.

None of these is the model being "bad". It is the model being given a human-shaped output with the useful part missing.

## What an Agent-Shaped Diff Contains

If we design the output for the reader that is going to act on it, the list is short:

1. **What kind of change.** Text changed, color changed, element moved, element added or removed, size changed. Not "pixels differ".
2. **Where.** Regions with coordinates, so the agent can map them to a component or selector instead of staring at an image.
3. **How big.** A region that is 4px wide is a different story from one that is half the viewport.
4. **A verdict-ready summary.** A sentence or two, e.g. "the heading moved down by 8px and everything below it shifted with it" so a single root cause is visible.
5. **Images on demand.** Pointers to the expected, actual and diff images, to be opened only when the text is not enough.

In JSON terms, something of this shape (illustrative, not an actual Pixsame format):

```json
{
    "test": "pricing page / desktop",
    "status": "changed",
    "summary": "One region changed: the primary button is 8px lower than in the baseline.",
    "regions": [
        {
            "kind": "moved",
            "box": { "x": 640, "y": 312, "width": 180, "height": 44 },
            "delta": { "x": 0, "y": 8 }
        }
    ],
    "images": {
        "expected": "baseline/pricing-desktop.png",
        "actual": "run/pricing-desktop.png",
        "diff": "run/pricing-desktop.diff.png"
    }
}
```

<!-- TODO(pixsame): replace the illustrative JSON with the real output format of Pixsame once verified against the repo, and say which of these fields are actually shipped. -->

With this, the agent can often decide without opening a single image: "I changed the button's margin, the button moved by 8px, that is the intended change, update the baseline" or "I did not touch that, investigate".

## Three Rules for Wiring Visual Tests into an Agent Loop

Regardless of the tool you use:

1. **Text first, images last.** Give the agent a compact, structured summary, and let it request pixels only when the summary is ambiguous.
2. **Never let it auto-approve silently.** A baseline update is a decision. Have the agent state what changed and why it is intended, and keep a human (or a clear policy) in the loop for what gets approved.
3. **Make the environment deterministic first.** An agent chasing flaky failures burns tokens on noise. See [Screenshot Tests Aren't Flaky, Your Environment Is](/post/screenshot-tests-arent-flaky-your-environment-is/).

## Where Pixsame Fits

[Pixsame](https://pixsame.com) is a visual regression testing tool by FRSource, and agent-readable output is one of the reasons we care about this topic.

<!-- TODO(pixsame): describe, based on the repo, what Pixsame currently gives an agent (text output, structured results, moved-vs-changed detection, etc.). Only list what is shipped; leave anything planned out of the article. -->

> **[Placeholder]** Add a real before/after: the same failing run as seen by an agent through (a) plain pixel-count output and (b) Pixsame's output, with the agent's resulting action.

## Takeaway

The red blob was a great interface for the human at the end of the pipeline. Agents are a new reader, with different needs: they do not want a picture of the difference, they want a description of it. Give them the sentence, the coordinates and the kind of change, and keep the pixels for the cases that need them.
