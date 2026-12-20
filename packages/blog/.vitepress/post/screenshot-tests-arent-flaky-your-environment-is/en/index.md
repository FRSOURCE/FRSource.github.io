---
description: >-
    "Flaky" visual tests are rarely random. Fonts, rasterizers, clocks and
    animations differ between runs, and each one can be pinned down. Here is a
    checklist for making screenshots boring again.
head:
    - - meta
      - name: keywords
        content: >-
            visual regression testing, flaky tests, CI, screenshots, Playwright,
            Cypress, fonts, deterministic tests, Pixsame
image:
    src: /post/screenshot-tests-arent-flaky-your-environment-is/splash.webp
    alt: 'Title card: "Screenshot tests aren''t flaky, your environment is"'
author: frs
---

# Screenshot tests aren't flaky, your environment is

Every team that adopts visual regression testing goes through the same arc. Week one: "wow, it caught a real bug". Week six: "why does this fail on CI but pass locally?". Week twelve: someone raises the threshold, someone else adds `test.skip`, and the suite quietly dies.

The word we reach for is _flaky_. But flaky implies randomness, and a screenshot test is one of the least random tests you can write. Same code, same browser, same machine, same pixels. When the pixels change, something in the environment changed, and that something is usually findable.

Let's go through the usual suspects, in rough order of how often they bite.

## A screenshot is a build artifact

A screenshot is not a picture of your app. It is a picture of your app rendered by a specific stack:

```
your code + data + time + browser build + OS text stack + fonts + GPU/rasterizer + viewport
```

A functional test depends only on the first part of that equation. A visual test depends on all of it. So when it "flakes", don't ask how to make it tolerate the difference. Ask which term of the equation just moved.

## Suspect 1: fonts

Fonts are the number one cause, and the sneakiest one, because the page _looks_ fine to a human.

- The font your CSS asks for is not installed on the CI image, so the browser falls back to another one.
- It is a web font that has not finished loading when the screenshot is taken.
- It is the same font family, but in a different version, or with different hinting and anti-aliasing on a different OS.

What to do about it:

- Self-host the fonts you use and wait for them with `await page.evaluate(() => document.fonts.ready)` before the screenshot.
- Install the fonts you rely on in the CI image explicitly, instead of trusting whatever the base image ships.
- Treat "which fonts does this image have" as part of the test environment definition.

## Suspect 2: same Chromium, different pixels

Even with the same browser version, Chrome hands text rasterization over to the operating system. So a macOS screenshot never matches a Linux CI screenshot byte for byte. A baseline recorded on a laptop is, to put it politely, a souvenir from that laptop.

How big is the gap? The docs of Pixsame's analysis package say that the same page differs in 1 to 9 percent of its pixels between macOS, Linux and Windows. Keep that number in mind for the threshold section below.

The fix is boring and it works: record and compare baselines in the same environment, always. Usually that means a pinned container image, used both by developers (when they update baselines) and by CI.

```bash
# Run the visual suite in a pinned container instead of on the host.
# Replace the tag with the exact version of your @playwright/test.
docker run --rm -v "$PWD":/work -w /work \
  mcr.microsoft.com/playwright:v<your-playwright-version>-noble \
  npx playwright test --update-snapshots
```

Pin the tag. A floating tag only moves the flakiness from your code to your base image.

## Suspect 3: time

Dates, relative timestamps ("3 minutes ago"), countdowns, "good morning" greetings. If your UI knows what time it is, your screenshot knows too.

Freeze the clock before the page loads. In Playwright:

```ts
await page.clock.install({ time: new Date('2026-01-15T10:00:00Z') });
await page.goto('/dashboard');
```

Most test runners have an equivalent. Either way, install it before the app boots, so that no timer gets scheduled against the real clock.

## Suspect 4: motion and things that blink

- CSS transitions and animations caught mid-flight.
- Carets blinking in focused inputs.
- Carousels, spinners, skeletons that swap for real content.
- Smooth scrolling.

Playwright's `toHaveScreenshot` already disables CSS animations and hides the caret by default, and Pixsame's `matchImage` does the same (the `deterministicRendering` option, on by default). For everything else, like carousels and auto-playing video, the honest answer is to stop them in the app under test, for example with a `?test=1` flag or a reduced-motion preference, rather than hoping the screenshot lands on the right frame.

## Suspect 5: data and network

If the page shows data from a real backend, the screenshot is a snapshot of that backend's mood. Randomized avatars, "recommended for you", ads, A/B test variants, timestamps in API responses.

- Mock or seed the data so the same request yields the same response.
- Block third-party widgets you do not own.
- Wait for the _state_ you want (a request finished, a selector is present), not for an arbitrary `waitForTimeout`.

## Suspect 6: the screenshot is taken at the wrong moment

Lazy-loaded images, content that appears on scroll, layout shifting after hydration. The test that "usually passes" is often a race between the screenshot and the last bit of rendering. Make the page declare when it is ready, and take the screenshot after.

## What about just raising the threshold?

It is tempting. A tolerance of "1% of pixels may differ" makes the red go away. But a threshold is a blunt instrument: it hides environment noise and small real regressions (a button shifted by 1px, a color that is slightly off) with the same stroke. And as we saw above, the gap between two operating systems can be bigger than that 1% anyway. You traded a noisy test for one that is quietly wrong.

Use a threshold to absorb anti-aliasing-level differences that you have already investigated. If you find yourself raising it repeatedly, one of the suspects above is still at large.

## A checklist

Before blaming flakiness, check that your visual suite:

1. Runs in a pinned container image, locally and on CI.
2. Has the fonts installed and waits for `document.fonts.ready`.
3. Freezes the clock before the app loads.
4. Disables animations and hides the caret.
5. Uses mocked or seeded data and blocks third-party content.
6. Waits for an explicit ready state, not a timeout.
7. Keeps the threshold as low as it can be.

## Where Pixsame fits

I work on [Pixsame](https://pixsame.com), a set of visual regression tools that keep baselines in your repo. No tool can make a non-deterministic environment deterministic, but it can make the cause easier to see, so a failure is not just a red blob you have to squint at. Two things in [the Playwright package](https://pixsame.com/playwright/) target the suspects above.

The first is `remoteBrowser()`. It runs the browser inside the official Playwright Docker image, while the test runner, your dev server and your editor stay on the host:

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';
import { remoteBrowser } from '@pixsame/playwright-visual-regression-diff/remote';

const remote = remoteBrowser({ keepAlive: true });

export default defineConfig({
    globalSetup: remote.globalSetup,
    globalTeardown: remote.globalTeardown,
    use: { connectOptions: remote.connectOptions },
});
```

The image tag is derived from your `@playwright/test` version, so the pixels you approve locally are the pixels CI produces (on GitHub Actions you can run the same image as the job's `container`). The first run pulls about 2 GB, so it is worth doing ahead of time.

The second is the failure message. Right after each screenshot, Pixsame stores a snapshot of the page's layout inside the PNG. When a comparison later fails, it matches the elements of both snapshots and says what happened, with a sentence like "One element moved down by 40 px" instead of a pixel count, and a list of changes per element (`button.checkout "Checkout": border-radius 8px → 4px`). It also records what rendered each image, so a diff between a macOS baseline and a Linux run can be labelled `cross-os` when only rendering differences explain it, instead of looking like a regression. That turns "everything changed a little" into something you can recognize at a glance and tell apart from one region that really changed.

## Takeaway

Visual tests earn their reputation for flakiness by being honest: they notice every change in the rendering stack that a functional test ignores. Pin that stack down and they turn into some of the most stable tests you have. Keep the threshold low, and keep your environment boring.
