---
description: >-
    Pixsame published a benchmark of two AI models finding changes on web pages, from screenshots and from text. An outside reading of what the numbers show, what they don't, and how far to trust them.
head:
    - - meta
      - name: keywords
        content: >-
            AI coding agents, screenshots, visual regression testing, benchmark, Claude, Gemini, DiffSpot, pixsame
image:
    src: /post/what-ai-models-miss-in-screenshots/splash.webp
    alt: 'Two near-identical screenshots with a few small differences circled'
author: frs
---

# What AI Models Miss in Screenshots

_Disclosure: the author of this blog is also behind Pixsame, the tool whose benchmark is discussed here. The numbers below are Pixsame's own, not independent ones._

A coding agent edits a component and wants to know whether the page still looks right. The usual answer is to take a screenshot before and after and let the model compare them. Pixsame, a visual testing tool, has published a benchmark that asks how well that works, and what happens when the model is handed text instead.

This post reads that benchmark the way an outside analyst would: what it measured, what the numbers say, and what they can't say. It is based on [the benchmark section of the Pixsame agents page](https://pixsame.com/agents/#benchmark) and on the README files in [the `benchmark` folder of the Pixsame repository](https://github.com/pixsame/pixsame/tree/main/benchmark), read on 22 December 2026. Nothing was re-run. The individual answer files were not read, only the summaries.

## What was compared

The setup is simple. Each model got the same changed pages twice. Once as two screenshots, once with what Pixsame says about them. The score is the number of changes the model did **not** find.

"What Pixsame says" comes in two forms, and the difference matters:

- **`pixsame snap`** loads a page and prints text: which element changed, which style, from what to what, and what else moved that nobody meant to touch. For example `button.checkout "Checkout": border-radius 8px → 4px, padding 12px → 16px`. It needs a running page.
- **A pixel comparison**, used where only screenshots exist. It says where pixels differ and cuts those areas out of both images. It does not know what an element is, so it can't say "the border radius went from 8px to 4px".

Two sets of changes were used:

- **Pixsame's own pages.** 290 single CSS changes on ten pages, in 29 kinds (colour, padding, line height and so on).
- **DiffSpot.** 234 changed pairs of real web pages from [a benchmark by Tencent](https://arxiv.org/abs/2605.29615). DiffSpot ships screenshots and no pages, so `snap` can't run there. On that set the "with Pixsame" numbers come from the pixel comparison.

## The numbers

Changes missed, as the agents page shows them (lower is better):

| Set                                           | Model             | Two screenshots | With Pixsame |
| --------------------------------------------- | ----------------- | --------------- | ------------ |
| Our pages: 290 single CSS changes on ten pages | Claude Sonnet 5.5 | 18 missed       | 3 missed     |
| Our pages: 290 single CSS changes on ten pages | Gemini 4 Carbon   | 24 missed       | 0 missed     |
| DiffSpot: 234 changed pairs of real web pages | Claude Sonnet 5.5 | 28 missed       | 15 missed    |
| DiffSpot: 234 changed pairs of real web pages | Gemini 4 Carbon   | 34 missed       | 12 missed    |

Source: [pixsame.com/agents](https://pixsame.com/agents/#benchmark). On DiffSpot the "With Pixsame" column is the pixel comparison, not `snap`.

Two more figures from the same page:

- Gemini listed a difference on 13 of 36 identical screenshot pairs. With Pixsame's output it did that on none.
- A check from `snap` output costs about a third of what two screenshots cost for Claude, and under a fifth for Gemini. The repository gives the per-answer figures: $0.0049 against $0.0158 for Claude, and $0.0032 against $0.0178 for Gemini.

## What the numbers say

**Screenshots are good, but not at everything.** On Pixsame's pages Claude finds 94% of the changes from two screenshots. The page says both models read colours and big moves well. What they lose are small things. Line height is the sharpest case: Claude and Gemini each found 1 of 10 from screenshots, and all 10 from `snap`. Gemini found 5 of 10 letter-spacing changes from screenshots, and Claude found 7 of 10 padding changes. The page's own heading for this: a few pixels of spacing do not show on a screenshot.

**Small things are the ones an edit breaks by accident.** That is the argument for the whole idea. An agent that changes a button's border radius will look at the button. It is less likely to notice that a paragraph under it moved down by 8 pixels. `snap` has a `--only` option for this: name the element you meant to change, and everything else is printed first as `OUTSIDE`.

**A model without evidence invents some.** Gemini reporting a difference between two identical images, 13 times in 36, is a different kind of failure from missing a change. For an agent that decides whether to keep an edit, a false alarm costs time and a miss costs correctness.

**The gap shrinks on pages Pixsame didn't write.** On DiffSpot, Claude goes from 28 missed to 15, and Gemini from 34 to 12. That is still roughly half or better, but it is a smaller story than 18 to 3 and 24 to 0. The repository explains why: Claude finds 88% of DiffSpot changes from screenshots alone, so "the benchmark has little room left". Most of the gain there is rounded corners, and the pixel arm costs more than screenshots alone, because the agent reads the crops on top of them.

## What the numbers don't say

This is where a reader should slow down. Most of the following is stated on the page or in the README, which is to the benchmark's credit.

- **The vendor ran it, on its own pages, with its own tool.** The page says the ten pages are ones `snap` "was never adjusted to". The repository adds the history. A first pilot had `snap` finding 77% of changes, below the 87% from screenshots, and the tool was then changed after the pilot and after two further rounds. Only the final ten pages count as a result, and nothing was changed for them. That is a reasonable protocol. It is still a protocol run by the party that wants the result.
- **The two models were not run alike.** The page: "Claude ran inside Claude Code, Gemini through its API." Claude is a real agent with its own instructions and tools. Gemini is a bare model call with every file attached. The repository says the two rows' costs do not compare. Only the share of changes found does.
- **The two models were not run at the same time.** Claude's figures on Pixsame's pages are from the final run, before three misses were fixed. Gemini ran after the fixes. The page says that after the fixes Claude misses 17 from screenshots and none from `snap`. So Claude's 18 → 3 and Gemini's 24 → 0 are not measured on the same version of the tool. Claude's 17 and 0 after the fixes is the fairer comparison with Gemini's 24 and 0.
- **One of Claude's three `snap` misses wasn't the model's fault.** The repository says that in one case the benchmark's own answer key said "wider" for letter spacing that got narrower. The agent and `snap` said "narrower", and the case was scored as a miss anyway. The key was fixed afterwards. This cuts in Pixsame's favour, but it also shows that the scoring has errors and that a judge model decides hits and misses.
- **Every change is one CSS property on one element.** The page itself says: "A real edit touches more." Real changes involve new markup, scripts, images and several properties at once. None of that is measured.
- **The pages are small.** The repository describes forty to eighty elements each. A real application page is bigger, which probably makes screenshots harder and text longer. Neither effect is measured.
- **Two models only.** Nothing here says how other models do, or how Gemini does inside an agent.
- **The DiffSpot arm isn't `snap`.** It tests a weaker thing, a pixel comparison with crops. The repository is open about this: nothing on that set says anything about `snap`. It does show that the pixel step helps on pages Pixsame didn't write.

## How much to trust this

A fair summary is **useful, directional, and not independent.**

What deserves some trust:

- **The direction is plausible and shows up in all four comparisons.** Giving a model text that says "padding went from 12px to 16px" beats asking it to spot 4 pixels in an image. That is hardly surprising, and the data fits.
- **The test hygiene is better than average for a vendor benchmark.** The pages came before the final scoring. A change with no visible effect isn't used. The "no difference" check on unchanged pages is exact and needs no judge. Failures are listed, including the ones in Pixsame's own tool, and the DiffSpot arm borrows another party's questions and judge prompt.
- **It can be checked.** The page says "the pages, the harness and every answer are in the repository", and the repository contains the harness, the answers and the verdicts of the judge.

What deserves less:

- **The headline gaps (18 → 3, 24 → 0) come from the setup that is most favourable to the tool**: its own pages, single changes, the properties `snap` can name. The repository's README says so itself: every kind of change in the set is "one the tool can now name or point to".
- **The 0 missed figures are small-sample figures.** 290 changes is a decent sample for a vendor benchmark, but a perfect score on it is a statement about this set, not a promise.
- **Mixed run timing and different harnesses** mean the Claude and Gemini rows shouldn't be ranked against each other. Read each model against itself.
- **One judge model decides hits.** The verdicts are saved, so this can be audited, but the audit hasn't been done here.

If you build an agent loop for front-end work, the benchmark is a reason to try structured diffs, not a reason to believe a specific percentage. The fair test is your own pages, with changes bigger and messier than a single CSS property.

## What a reader could replicate

The repository gives enough to repeat the main run. It needs Node 20.9 or later, Google Chrome and a signed-in Claude Code. The README gives the commands and puts the cost of the final set, three arms, at about $10 at list prices. A Gemini run needs an API key. The DiffSpot arm needs the dataset file (533 MB) from Hugging Face, and the README puts its cost at about $11 for the answers and $8 for judging.

Cheaper checks, which don't need the whole harness:

- Take the per-kind table (`results-final/sonnet/RESULTS.md`) and see which kinds of change screenshots missed. Line height is 1 of 10, padding 7 of 10, letter spacing 8 of 10 for Claude. Then try those on your own components.
- Look at the answers behind the misses. The repository saves each answer with its verdict, so it is possible to judge the judge.
- Run `npx pixsame snap` on a page you are about to change, make the edit, run it again, and compare what it reports with what you intended to change.

## Closing

The strongest claim in the benchmark is a modest one: models read big changes off screenshots well and small ones badly, and giving them text helps. The weaker claims, a near-perfect score and a model-to-model comparison, are the ones to hold loosely. Everything else depends on how closely your own pages and edits resemble the ten pages in the repository.
