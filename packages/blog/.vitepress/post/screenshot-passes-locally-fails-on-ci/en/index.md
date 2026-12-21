---
description: >-
    Same browser version, same fonts, same test, different pixels. Here is why
    visual regression screenshots pass on your laptop and fail on CI, how to
    tell which cause you are hitting, and what actually fixes it.
head:
    - - meta
      - name: keywords
        content: >-
            visual regression testing, screenshot testing, flaky tests, CI,
            Playwright, font rendering, pixelmatch, Docker
image:
    src: /post/screenshot-passes-locally-fails-on-ci/splash.webp
    alt: 'A laptop and a CI server showing the same button with slightly different pixels'
author: frs
---
# Why your screenshot passes on your laptop and fails on CI

You open the PR. Green locally. Red on CI. The diff image shows a button, and
you cannot see what is wrong with it. Same browser version. Same font. Same
test. **Different pixels.**

I have lost more hours to this than to any real visual bug. So let's go through
why it happens, how to tell which cause you are looking at, and what actually
fixes it.

<!--
TODO(user): EVIDENCE NOT YET CAPTURED. The worker's sandbox could not launch
Chromium or Docker, so no screenshot or number in this post has been measured.
Run the harness from "Measure it yourself" on macOS and inside
mcr.microsoft.com/playwright, then fill each TODO(user) below with the real
crops (webp, in this folder) and pixelmatch figures. Do not publish with
placeholders left.
-->

## The symptom

A screenshot test is a comparison of two bitmaps. For it to be meaningful, the
same page has to produce the same bitmap every time. It does not, because a
screenshot is not a picture of your HTML. It is the output of a pipeline:
layout, font selection, a text rasterizer, a graphics backend and a colour
pipeline. Change any stage and the pixels change, even when the DOM is
identical.

The typical failure looks like this: the diff is mostly empty, with a thin
fuzz around every piece of text. That fuzz is your first clue. It points at
anti-aliasing, not at a layout change.

TODO(user): insert a diff image of the same page captured on macOS and in the
Linux container, with the real pixelmatch mismatch count and percentage.

## Five causes, one at a time

### 1. The OS text rasterizer

macOS draws text with its own engine (Core Text). Chromium on Linux uses
FreeType, and its glyph outlines can be hinted, meaning nudged to fit the pixel
grid. The same glyph, from the same font file, ends up with different edge
coverage.

TODO(user): zoomed side-by-side crop of one word, macOS vs Linux container.

### 2. Subpixel positioning and text smoothing

Where does the letter "e" start: at x=10 or x=10.4? Whether the engine snaps to
whole pixels or keeps the fraction changes every glyph edge. Add LCD
(subpixel) text smoothing on top, where the colour fringes differ per
platform, and you get a different edge on every letter.

TODO(user): crop of the same text shifted by a fraction of a pixel, with the
measured mismatch.

### 3. Missing fonts and font fallback

This is the one that causes the largest diffs. Your CSS says
`font-family: "Inter", sans-serif`. On your laptop it is installed. In a slim
CI container it is not, so the browser walks down the list and uses whatever
`sans-serif` means on that machine. Line breaks move, buttons change width,
and the diff lights up.

TODO(user): crop of one component with the font installed vs falling back.

### 4. GPU versus software rendering

Your laptop rasterizes on the GPU. A CI runner usually has none, so the browser
falls back to a software path. The two can differ in gradients, shadows,
blurs and the way edges are anti-aliased.

TODO(user): run with and without GPU rasterization on the same machine and
report whether the output actually differs. Do not claim an effect that you
did not measure.

### 5. Device scale factor

A retina laptop has a device scale factor of 2. A CI browser has 1. The
screenshot is then 2x the pixel size, so the comparison does not even start:
the images have different dimensions. Many tools either fail outright or
resample, which blurs everything.

TODO(user): print the PNG dimensions at scale factor 1 and 2 for the same
viewport.

## How to tell which cause you have

Do not guess. Bisect.

- **Do the image dimensions match?** If not, it is the device scale factor or
  a viewport difference. Stop here.
- **Does the diff cover whole blocks, with shifted text or different line
  breaks?** Missing font. Check which family actually rendered.
- **Is it only a thin fuzz around glyph edges?** Rasterizer, hinting or
  subpixel positioning. This is the OS, and nothing in your code will fix it.
- **Does it differ between two runs on the same machine?** Then it is not the
  OS. Look for animations, caret blink, lazy images or time-dependent content.
- **Does it vanish when you run both in the same container image?** That
  confirms an environment difference rather than a bug in your page.

The last one is the most useful, and the next section is built on it.

## What actually fixes it

**Generate and compare baselines in the same environment.** The same OS, the
same container image, the same browser build. For Playwright that means running
the tests in the official `mcr.microsoft.com/playwright` image, on your laptop
too, not only on CI. Boring, and it works.

**Bundle your fonts.** Load web fonts from files you ship, and wait for
`document.fonts.ready` before the screenshot. Do not rely on a font that
happens to be installed on a machine.

**Remove time from the page.** Disable animations and transitions, hide the
text caret, and freeze or mock anything that depends on the clock. Playwright
has `animations: 'disabled'` and `caret: 'hide'` in the screenshot options.

**Use tolerance as a last resort.** A threshold hides environment noise, but it
also hides real changes. If you need one, you probably still have an
environment problem to fix first.

## Measure it yourself

I would rather you did not trust my word for this. This script captures one
page and prints the pixelmatch result against a baseline. Run it once on your
machine, once in the container, and compare the two PNGs.

    // capture.mjs (run it with: node capture.mjs <out.png>)
    import { chromium } from 'playwright';

    const browser = await chromium.launch();
    const page = await browser.newPage({
        viewport: { width: 400, height: 220 },
        deviceScaleFactor: 1,
    });
    await page.setContent(`
        <style>
            body { margin: 20px; font: 16px "Helvetica Neue", Arial, sans-serif; }
            .card { width: 320px; border: 1px solid #ccc; border-radius: 8px; padding: 12px; }
        </style>
        <div class="card"><h1>Quarterly report</h1><p>Wave AVA fi fl 1234567890</p></div>
    `);
    await page.evaluate(() => document.fonts.ready);
    await page.screenshot({
        path: process.argv[2],
        animations: 'disabled',
        caret: 'hide',
    });
    await browser.close();

<!-- TODO(user): this snippet was not executed by the worker. Run it, adjust if needed, and replace it with the exact script you used. -->

And the comparison:

    // diff.mjs (node diff.mjs a.png b.png)
    import fs from 'node:fs';
    import { PNG } from 'pngjs';
    import pixelmatch from 'pixelmatch';

    const a = PNG.sync.read(fs.readFileSync(process.argv[2]));
    const b = PNG.sync.read(fs.readFileSync(process.argv[3]));
    const mismatched = pixelmatch(a.data, b.data, null, a.width, a.height, {
        threshold: 0.1,
    });
    console.log(`${mismatched} of ${a.width * a.height} pixels differ`);

TODO(user): paste the real numbers from your run here, with the Playwright,
browser and OS versions.

## The takeaway

When a screenshot differs between two machines, the question is not "how much
tolerance do I need". It is "which stage of the pipeline is different". Find
that stage, remove the difference, and you can keep the threshold at zero.

If you use Cypress or Playwright, the [Pixsame](https://pixsame.com) plugins
handle the comparison part. Full disclosure: I build them. The environment
part is still on you, and it is worth the afternoon.
