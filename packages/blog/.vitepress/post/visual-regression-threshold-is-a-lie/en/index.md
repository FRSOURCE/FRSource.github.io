---
description: >-
    A percent-mismatch threshold scales with the size of your screenshot, not
    with the size of your change. Real pixelmatch numbers show why, and what to
    use instead.
head:
    - - meta
      - name: keywords
        content: >-
            visual regression testing, pixelmatch, threshold, screenshot testing,
            playwright, cypress, anti-aliasing
image:
    src: /post/visual-regression-threshold-is-a-lie/splash.webp
    alt: 'A zoomed-in before, after and diff of a one-letter typo on a blue button, with the changed pixels in red'
author: frs
---

# A threshold of 0.1% is a lie

Almost every visual regression setup I have seen has a line like `maxDiffPixelRatio: 0.001` in its config. It looks responsible. It feels like "a little tolerance for noise". I think it quietly switches your test off for exactly the changes you care about most.

Here is the claim: **a percentage of the image is a measure of the screenshot, not of the change.** The same one-letter typo is a different percentage on a phone-sized capture and on a full-page desktop capture. The same 1px border passes on one and fails on the other. I wanted to know how bad it gets, so I measured it.

## The experiment

I built a small page: a header, a big hero, and three pricing cards. Then I made two tiny changes to it:

- **A typo:** "Subscribe" became "Subscibe" on the Pro plan button.
- **A 1px border:** a 1px inset `box-shadow` on the Pro plan card. I used a shadow instead of a real `border` because a real border grew the card by 2px, and pixelmatch refuses to compare images of different sizes. That is a failure in its own right, but a different story.

I captured the original and both variants with Playwright 1.66.1 (headless Chromium, macOS, device scale factor 1), full page, at **400px and 1920px** viewport width. Then I compared them with pixelmatch 7.1.0 and its defaults (`threshold: 0.1`, `includeAA: false`). The images and numbers below are what came out, unedited. Everything was rendered by the same browser on the same machine, so the only differences are the ones I introduced.

Here is the typo, zoomed in 4x. Before, after, and what pixelmatch painted:

![Before, after and diff of the typo, zoomed in](/post/visual-regression-threshold-is-a-lie/typo-zoom.webp)

You can see why it counts as many pixels as it does: the button got one letter shorter, so the text *and* the right edge of the button moved.

The 1px card border looks like this up close. The diff is a thin red outline around the card:

![Before, after and diff of the 1px card border, zoomed in](/post/visual-regression-threshold-is-a-lie/border-zoom.webp)

## The numbers

| Change | Capture | Image size | Mismatched pixels | Mismatch % |
| --- | --- | --- | ---: | ---: |
| Typo | full page, 400px wide | 400×1614 | 365 | 0.0565% |
| Typo | full page, 1920px wide | 1920×1162 | 365 | 0.0164% |
| 1px card border | full page, 400px wide | 400×1614 | 1004 | 0.1555% |
| 1px card border | full page, 1920px wide | 1920×1162 | 1058 | 0.0474% |
| Typo | the card only | 363×190 | 365 | 0.5292% |
| 1px card border | the card only | 363×190 | 1078 | 1.5630% |

Now put a `0.1%` threshold on top of that:

- **The typo passes on both full-page captures.** 0.0565% and 0.0164% are both below 0.1%. A broken word on a pricing button ships.
- **The 1px border passes at 1920px and fails at 400px.** It is the same change on the same card (1,004 vs 1,058 pixels, so roughly the same count). The verdict depends on how much empty page surrounds it.
- **Captured as a component, both fail loudly**, at 0.53% and 1.56%.

Look at the typo rows again. **The count is 365 in every capture.** The percentage moved by 3.4x only because the denominator did. If you are asking "did something change that a person would notice?", the count is the honest number and the percentage is a distraction.

![Full page diff at 1920px: the typo is a tiny speck on the Pro plan button](/post/visual-regression-threshold-is-a-lie/fullpage-diff-typo.webp)

That speck on the button is what 0.0164% looks like. You would not spot it in review either, which is the real problem: a threshold hides it from the machine, and the page size hides it from you.

The 1px border is no easier on the full page at 1920px:

![Full page diff at 1920px: the card border is a faint red outline](/post/visual-regression-threshold-is-a-lie/fullpage-diff-border.webp)

## Why we do this anyway

A threshold treats a symptom. The symptom is flaky tests: text anti-aliasing that differs between machines, a GPU that rounds differently, a font that loads late. So someone adds `0.1%` and the flakiness goes away. The noise did not go away. It just became smaller than the number, and **everything real that is smaller than the number went with it.**

And the number is not even stable. Add a long footer to the page and your tolerance in pixels grows. Redesign the layout to be taller and your carefully tuned threshold silently loosens. Nobody revisits it, because the tests are green.

## What I would use instead

### 1. Test components, not pages

The last two rows of the table are the cheapest improvement on offer. Screenshot the element, not the document. A 363×190 image has a tiny denominator, so a percentage threshold is much less able to hide a real change. It also stays stable when someone adds a section to the page above it.

### 2. Count pixels, not percentages

If you must tolerate something, tolerate a number of pixels. `maxDiffPixels: 10` means the same thing on every screenshot you own. You can reason about it: "ten pixels is a bit of anti-aliasing, 365 is a word". Playwright's `toHaveScreenshot` supports this directly as `maxDiffPixels`, next to `maxDiffPixelRatio`.

### 3. Know what pixelmatch's two knobs actually do

People mix these up, so here is what I measured on the 1920px captures:

| `threshold` | `includeAA` | Typo | 1px border |
| ---: | --- | ---: | ---: |
| 0.1 (default) | `false` (default) | 365 | 1058 |
| 0.1 | `true` | 480 | 1104 |
| 0 | `false` | 378 | 1058 |
| 0 | `true` | 556 | 1142 |
| 0.3 | `false` | 350 | 1042 |

- **`threshold`** is a *per-pixel* colour tolerance (0 to 1, in YIQ colour space). It answers "how different must two pixels look before I count this one?". It does not limit how many pixels may differ.
- **`includeAA`** controls anti-aliasing. By default pixelmatch detects anti-aliased pixels and does *not* count them. Switching it to `true` counts them, which is why the numbers go up.

These are the right place to put your tolerance for noise: per-pixel, small and understandable. A colour tolerance of 0.1 forgives a pixel that is off by a hair. A ratio of 0.1% forgives a thousand pixels that are off by a lot. They are not the same kind of leniency.

One caveat I want to be fair about: ignoring anti-aliased pixels is a heuristic. A change that only alters edge pixels, such as a very slightly different font weight, can be partly invisible with `includeAA: false`. That is the price of not failing on rendering noise.

### 4. Mask regions, not the whole image

If one area is dynamic, a clock or an avatar, mask or exclude **that area**, not the whole image. A hole of a known size beats a global fudge factor, and the rest of the page keeps zero tolerance.

### 5. Zero tolerance, after you fix determinism

This is the opinionated part. I think the right default for visual tests is **zero**, and the reason it feels impossible is that people reach for a threshold before they have made the capture deterministic. Pin the browser and OS (the same container for baselines and CI), bundle your fonts, disable animations and carets, freeze the clock, wait for images. When two captures of the same code are identical, any difference is a real difference, and you no longer need to guess how big is "too big".

My experiment was the easy case: one machine, one browser build. Between a laptop and CI that stops holding, and the fix is the same container for both, not a bigger number. (For background on why screenshots differ between machines, [visual-regression.dev](https://visual-regression.dev/learn/why-screenshots-flake) has a neutral write-up.)

## Fair play: when a percentage is fine

I do not think percentages are always wrong.

- **Whole-page screenshots of very similar pages**, such as a design-system gallery or marketing pages with a stable layout, are not the worst case. If every capture is the same size, the ratio and the count are just two views of the same number.
- **Exploratory or smoke checks.** "Alert me if more than 5% of the page changed" is a reasonable question for a "did the whole theme break" test. It is a coarse tool for a coarse question.
- **Your noise is real and you cannot remove it yet.** Third-party embeds, video poster frames, or a legacy page you do not control. A ratio is an acceptable stopgap if it is a written-down, temporary choice.

The test is simple: **does your threshold scale with the thing you are trying to catch?** If the answer is no, you are not tolerating noise, you are tolerating change.

For comparison, here is a case where the percentage did its job. A 1px border around the *hero*, a much bigger element, mismatched 4801 pixels, which is 0.2152% of the 1920px page, and trips a `0.1%` threshold. Big changes get caught. It is the small ones that fall through.

## What to do on Monday

1. Look at your config. Find the threshold. Write down the page size it was tuned against.
2. Switch your most important tests to element screenshots.
3. Replace the ratio with `maxDiffPixels`, and keep per-pixel `threshold` at the default.
4. Remove the tolerance entirely on one test and see what actually flakes. Fix that cause instead of the number.

I'd be happy to be proven wrong on at least one of these, so tell me where your threshold earns its keep.
