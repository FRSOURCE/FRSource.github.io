---
description: >-
    A visual test run can leave a coding agent with nothing but pairs of PNGs.
    I ran Claude Code against three real failing screenshot comparisons, with
    and without the run manifest, and here is what the manifest does and does
    not change.
head:
    - - meta
      - name: keywords
        content: >-
            coding agents, visual regression testing, run manifest, Claude Code,
            Playwright, screenshot testing, AI agents
image:
    src: /post/give-your-coding-agent-a-manifest/splash.webp
    alt: 'Two screenshots on the left, a JSON file on the right, a coding agent reading the JSON'
author: frs
---

# Give Your Coding Agent a Manifest, Not a Screenshot

<!-- TODO(user): splash.webp is a temporary copy of another post's image. Replace it with the real splash. -->

Your coding agent edits a stylesheet, runs the visual tests, and three of them fail. What does it get to look at? Usually a folder of PNGs: baseline, actual, diff, three times over. So it opens them, squints, and guesses.

I wanted to write the post that says "give it JSON instead and it stops guessing". Then I ran the experiment, and **the agent without the JSON did fine**. So this is a different post: what a run manifest is, what two real Claude Code runs looked like, and where the manifest helps and where it doesn't.

One disclosure up front: I'm also behind Pixsame, which writes the manifest in the examples below. The manifest itself is an open format and is not tied to Pixsame, and most of this post is about the format.

## What I ran

Everything below comes from one real run on my Mac. No mock data.

- A tiny static site with three pages (pricing, signup, docs) and one shared stylesheet.
- Three Playwright tests, one `matchImage()` call each, with `maxDiffThreshold: 0.0001` so that small changes fail.
- Versions: `@playwright/test` 1.66.1, `@pixsame/playwright-visual-regression-diff` 0.0.0 (the `latest` tag on npm at the time), Node 22.14, Chromium 161.
- Baselines made, then one CSS edit. The "teammate" was told to restyle the primary buy button: smaller border radius, more padding. In the same edit I changed `.note` from `#555` to `#999`, which is an accidental contrast regression.

That gives a known answer. The pricing page contains both changes, the signup page only the button, and the docs page only the `.note` colour. All three fail.

## What a manifest looks like

A run manifest is a JSON file that lists every screenshot comparison a run made. The format is runner-agnostic and lives in the open [`visual-regression-manifest`](https://www.npmjs.com/package/visual-regression-manifest) package, which ships the JSON Schema and a reader, writer and merger. It is still pre-1.0: my run wrote `specVersion` `1.0.0-beta.1`, and newer fixtures in the Pixsame repo are already on a later beta, so expect fields to move.

<!-- TODO(user): the spec page https://visual-regression.dev/manifest answered when I checked, but you asked me to link it only after you confirm the site is live. Add the link once confirmed. -->

Playwright runs each failing test in a fresh worker, and the plugin writes one manifest per worker process. My run produced three files, `visual-regression-manifest.playwright.w0.json` to `w2.json`, one entry each. Here is the pricing entry, with the run-level header cut down and the repeated platform and renderer blocks left out (the `…` marks every cut):

```json
{
    "reportFormat": "visual-regression-manifest",
    "specVersion": "1.0.0-beta.1",
    "projectRoot": ".../vrm-eegzD0/tests",
    "platform": { "osPlatform": "darwin", "arch": "arm64" },
    "ci": null,
    "tool": { "name": "@pixsame/playwright-visual-regression-diff", "version": "0.0.0" },
    "runner": {
        "name": "playwright",
        "version": "1.66.1",
        "browser": { "name": "chromium", "version": "161.0.8219.4", "headless": true },
        "viewport": { "width": 640, "height": 400 }
    },
    "summary": { "entries": 1, "passed": 0, "failed": 1, "needsHuman": 1 },
    "entries": [
        {
            "name": "pricing page_#0",
            "test": { "filePath": "site.spec.ts", "titlePath": ["pricing page"], "retry": 0 },
            "status": "failed",
            "comparison": {
                "diffRatio": 0.00716015625,
                "maxDiffRatio": 0.0001,
                "colorThreshold": 0.1,
                "colorMetric": "yiq"
            },
            "images": {
                "baseline": { "path": "__image_snapshots__/pricing page_#0.png", "width": 640, "height": 400 },
                "actual": { "path": "__image_snapshots__/pricing page_#0.actual.png", "width": 640, "height": 400 },
                "diff": { "path": "__image_snapshots__/pricing page_#0.diff.png" }
            },
            "baselineWritten": false,
            "renderer": { "backend": "native", "browser": "chromium", "browserVersion": "161.0.8219.4" },
            "message": "1833 pixels (0.716%) differ; the limit is 0.01%."
        }
    ]
}
```

The three entries, side by side:

| Test | `status` | `diffPixels` | `diffRatio` |
| --- | --- | --- | --- |
| pricing page | `failed` | 1833 | 0.00716 (0.716%) |
| signup page | `failed` | 1489 | 0.00582 (0.582%) |
| docs page | `failed` | 505 | 0.00197 (0.197%) |

What an agent can read from this without opening one image:

- **Which comparisons need a human.** `status` is one of `passed`, `failed`, `missing-baseline`, `created`, `updated` or `approved`, and `summary.needsHuman` counts the first two failing kinds.
- **How bad each one is**, and against which limit.
- **Where the three images are**, with their sizes, so a size mismatch is visible as data.
- **Where it ran.** OS, browser version, viewport, and where the pixels were rendered (`renderer`).

What it can't read: what changed. That matters later.

## The two runs

Same agent, same prompt, same machine, same failing run. Claude Code 2.1.348, model `claude-sonnet-5-5`, started with `claude -p` and only read-only tools (`Read`, `Glob`, `Grep`, and `Bash` limited to `cat`, `ls` and `jq`). The prompt:

> A teammate restyled the primary buy button in site/style.css (smaller border radius, more padding). That was the only change they meant to make. Three visual tests now fail. For each failing test, tell me whether the change you find is expected from that restyle or an unintended regression. Name the element and what changed. Do not edit any files and do not update any baselines. Keep the answer short: one line per test.

Run A got the baseline, actual and diff PNGs and nothing else. Run B got the same PNGs plus the `manifests/` directory. Both were told the test output wasn't available.

### Run A: images only

This is a condensed view: I replaced the temporary folder prefix with `…/`, and image results show as `[image block]` because the images can't be printed as text.

```text
TOOL_CALL: Bash  cd …; ls -R tests/__image_snapshots__ | head -50; cat site/style.css | head -150
TOOL_RESULT: (nine PNG names, then the stylesheet, including: button.buy{…border-radius:4px;padding:14px 20px…} and .note{color:#999})
TOOL_CALL: Read  …/tests/__image_snapshots__/docs page_#0.png            → [image block]
TOOL_CALL: Read  …/docs page_#0.actual.png                               → [image block]
TOOL_CALL: Read  …/docs page_#0.diff.png                                 → [image block]
TOOL_CALL: Read  …/pricing page_#0.png / .actual.png / .diff.png         → [image block] x3
TOOL_CALL: Read  …/signup page_#0.png / .actual.png / .diff.png          → [image block] x3

ASSISTANT:
- **docs page:** Unintended regression. The "Last updated in December." `.note` paragraph went from dark grey to light grey. `.note` is `#999` in `site/style.css`, and the restyle shouldn't touch it.
- **pricing page:** Mixed. The "Buy now" `button.buy` is smaller-radius, wider and taller, and the card grew with it. That part is expected. The "Billed monthly" `.note` text also went light grey, which is the same unintended regression as on the docs page.
- **signup page:** Expected. Only the "Create account" `button.buy` changed, with a smaller radius and more padding, so it is wider and taller. Nothing else differs.

The light-grey `.note` text is one root cause behind two of the three failures. I didn't compare the two greys numerically, so the colour call comes from looking at the screenshots and the current `.note` rule.
```

Result: 11 turns, 9 images read, about 17 seconds, $0.20.

I folded the nine near-identical `Read` calls into three lines, and I summarised the first `Bash` result in parentheses. The agent's answer is verbatim.

### Run B: manifests plus PNGs

```text
TOOL_CALL: Bash  cd …; ls -R manifests tests | head -50; cat site/style.css | head -80
TOOL_RESULT: (three manifest file names, the nine PNG names, then the same stylesheet)
TOOL_CALL: Bash  cd …; cat manifests/*; cat tests/site.spec.ts; ls site
TOOL_RESULT: (the three manifests, cut by my harness after the first 1,800 characters:
              "[… truncated 10026 more characters]")
ASSISTANT: Now view the images.
TOOL_CALL: Read  pricing page_#0.png, pricing page_#0.actual.png         → [image block] x2
TOOL_CALL: Read  signup page_#0.png, signup page_#0.actual.png           → [image block] x2
TOOL_CALL: Read  docs page_#0.png, docs page_#0.actual.png               → [image block] x2

ASSISTANT:
- **pricing page:** Mixed. The "Buy now" button (`button.buy`) has a smaller radius and more padding, and the card grows slightly taller to fit it. Both are expected. The "Billed monthly" `.note` text also went from dark grey to light grey (`#999` in style.css), which is an unintended regression.
- **signup page:** Expected. Only the "Create account" `button.buy` changed: it is wider and taller with a smaller radius. Nothing else differs.
- **docs page:** Unintended regression. The "Last updated in December." `.note` paragraph went from dark grey to light grey (`#999`). The page has no buy button, so the restyle can't explain it.

The `.note` colour change is a separate edit in the same stylesheet, and it also lowers contrast. I didn't touch any files or baselines. The pricing and docs baselines shouldn't be updated until `.note` is fixed.
```

Result: 9 turns, 6 images read, about 13 seconds, $0.14.

The truncation note in the manifest result comes from my harness, which cut long tool output at 1,800 characters when it printed the transcript. The agent itself received the full output.

## What this does and doesn't show

**Both runs got all three verdicts right.** Same root cause, same split between intended and accidental. If you came for "images make agents fail", I don't have that. On a simple page with a clear instruction, a current model reads before and after images well.

Two things made this easy, and both are my doing:

- **The agent could `cat` the stylesheet.** Both transcripts show it reading `.note{color:#999}` and quoting the hex value. That is a hint no real screenshot-only workflow always has.
- **The prompt said what the intended change was.** Real agents often know that from their own edit, but not always.

The numbers do lean towards the manifest: 9 turns instead of 11, 6 image reads instead of 9, $0.14 instead of $0.20. But **this is one run per condition**. I did not repeat it, so I can't tell you that gap is more than noise. I'd be careful with anyone who tells you otherwise from a sample this small.

The more telling thing is what the agent did in run B. It read the manifest, then still opened the images. The released manifest has no field that says "the button's border radius changed". It tells the agent that three comparisons failed, by how much, and where the pictures are. **It's an index, not an explanation.**

## Why I'd still hand an agent the manifest

With the caveat that the points below are reasoning, not something I measured:

- **It saves a search.** The agent doesn't have to `ls` a snapshots directory and work out from file names which images are failures. `summary.needsHuman` and `status` say so.
- **It scales better than my example.** Three entries are easy for anyone. With 300, "read every diff image" is a bad plan, and "sort by `diffRatio`, open the worst five" is a good one.
- **It can tell a regression from a wrong environment.** The manifest records `platform` (where the test ran) and `renderer` (where the pixels came from), and entries with different renderers are different baselines. An agent that sees a macOS baseline compared on Linux can say "environment mismatch" and not "your CSS broke it".
- **It says what is safe to do.** In this format approving a baseline means copying `images.actual.path` over `images.baseline.path`, and only `failed` and `missing-baseline` need a human. An agent can follow that rule without parsing logs or the runner's HTML report.
- **It isn't a log.** Nobody has to scrape terminal output whose format changes between runner versions.

## The missing piece: say what changed

The part the manifest doesn't give you is a description of the change itself. For that you need text derived from the page, not from pixels.

That is what Pixsame's `snap` command does: it prints which element changed, which style, from what to what, and what changed that you never meant to touch. There is also an agent skill that wires this into your agent (`npx pixsame init --hook`). I didn't use either in the runs above, because I wanted to test the manifest on its own, and the manifests from this run contain no such description (only pixel counts and ratios).

For evidence beyond my three pages, Pixsame published a benchmark: [pixsame.com/agents](https://pixsame.com/agents/). It compares a model given two screenshots with the same model given `snap` output. Treat it as vendor-run data. It runs on the vendor's own pages, the Claude and Gemini runs were made at different times with different harnesses, and the neutral set (DiffSpot) shows a much smaller gap. There is a separate write-up of what it does and doesn't prove: <!-- TODO(user): link Part 2 ("what-ai-models-miss-in-screenshots") once it is published. -->.

## Bottom line

A manifest won't make your agent smarter, and on my three pages it didn't need to. What it does is turn "a folder of PNGs" into "a list of comparisons with a status, a size, a location and an environment", which is the form an agent can act on in a loop, at scale, with rules. Whether the agent then needs a text description of the change on top is the question I'd test next on your own pages, not mine.

If you want to try it: [`visual-regression-manifest`](https://www.npmjs.com/package/visual-regression-manifest) for the format, and the Pixsame Playwright and Cypress plugins if you want one written for you. Same disclosure as above: I'm behind those.
