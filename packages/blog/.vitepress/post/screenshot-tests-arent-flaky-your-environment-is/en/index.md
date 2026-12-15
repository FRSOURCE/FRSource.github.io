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

# Screenshot Tests Aren't Flaky, Your Environment Is

Every team that adopts visual regression testing goes through the same arc. Week one: "wow, it caught a real bug". Week six: "why does this fail on CI but pass locally?". Week twelve: someone raises the threshold, someone else adds `test.skip`, and the suite quietly dies.

The word we reach for is _flaky_. But flaky implies randomness, and a screenshot test is one of the least random tests you can write. Same code, same browser, same machine, same pixels. When the pixels change, **something in the environment changed**, and that something is usually findable.

This post is a field guide to those somethings, in rough order of how often they bite.

## A Different Mental Model

A screenshot is not a picture of your app. It is a picture of your app **rendered by a specific stack**:

```
your code + data + time + browser build + OS text stack + fonts + GPU/rasterizer + viewport
```

A functional test only depends on the first part of that equation. A visual test depends on all of it. So when it "flakes", don't ask "how do I make it tolerate this?". Ask "which term of the equation just moved?".

## Suspect 1: Fonts

Fonts are the number one cause, and the sneakiest one, because the page _looks_ fine to a human.

- The font your CSS asks for is not installed on the CI image, so the browser falls back to another one.
- The font is a web font that has not finished loading when the screenshot is taken.
- The same font family, but a different version or a different hinting/anti-aliasing setup on a different OS.

What to do:

- Self-host the fonts you use and wait for them: `await page.evaluate(() => document.fonts.ready)` before the screenshot.
- Install the fonts you rely on in the CI image, explicitly, instead of trusting whatever the base image ships.
- Treat "which fonts does this image have" as part of the test environment definition.

## Suspect 2: "Same Chromium, Different Pixels"

Even with the same browser version, text and shape rendering depend on the operating system's font stack, sub-pixel positioning and the rasterizer in use. A baseline recorded on a laptop is, to put it politely, a souvenir from that laptop.

The fix is boring and effective: **record and compare baselines in the same environment, always**. Usually that means a pinned container image, used both by developers (when they update baselines) and by CI.

```bash
# Example: run the visual suite in a pinned container instead of on the host.
# Replace the tag with the exact version of your test runner.
docker run --rm -v "$PWD":/work -w /work \
  mcr.microsoft.com/playwright:<your-playwright-version> \
  npx playwright test --update-snapshots
```

Pin the tag. A floating tag only moves the flakiness from your code to your base image.

## Suspect 3: Time

Dates, relative timestamps ("3 minutes ago"), countdowns, "good morning" greetings. If your UI knows what time it is, your screenshot knows too.

Freeze the clock before the page loads. In Playwright:

```ts
await page.clock.install({ time: new Date('2026-01-15T10:00:00Z') });
await page.goto('/dashboard');
```

Most test runners have an equivalent. Whichever you use, freeze it **before** the app boots; patching it afterwards leaves already-scheduled timers running on real time.

## Suspect 4: Motion and Things That Blink

- CSS transitions and animations caught mid-flight.
- Carets blinking in focused inputs.
- Carousels, spinners, skeletons that swap for real content.
- Smooth scrolling.

Playwright's `toHaveScreenshot` can disable CSS animations and hide the caret for you:

```ts
await expect(page).toHaveScreenshot({
    animations: 'disabled',
    caret: 'hide',
});
```

For everything else (carousels, auto-playing video), the honest answer is to stop it in the app under test, for example with a `?test=1` flag or a reduced-motion preference, rather than hoping the screenshot lands on the right frame.

## Suspect 5: Data and Network

If the page shows data from a real backend, the screenshot is a snapshot of that backend's mood. Randomized avatars, "recommended for you", ads, A/B test variants, timestamps in API responses.

- Mock or seed the data so the same request yields the same response.
- Block third-party widgets you do not own.
- Wait for the _state_ you want (a request finished, a selector is present), not for an arbitrary `waitForTimeout`.

## Suspect 6: The Screenshot Is Taken Too Early (or Too Late)

Lazy-loaded images, content that appears on scroll, layout shifting after hydration. The test that "usually passes" is often a race between the screenshot and the last bit of rendering. Make the page declare when it is ready, and take the screenshot after.

## What About Just Raising the Threshold?

It is tempting. A tolerance of "1% of pixels may differ" makes the red go away. But a threshold is a blunt instrument: it hides environment noise _and_ small real regressions (a 1px shift of a button, a color that is slightly off) with the same stroke. You traded a noisy test for a test that is quietly wrong.

Use a threshold to absorb **anti-aliasing-level** differences that you have already investigated, not as a substitute for investigating them. If you find yourself raising it repeatedly, one of the suspects above is still at large.

## A Checklist

Before blaming flakiness, check that your visual suite:

1. Runs in a **pinned** container image, locally and on CI.
2. Has the **fonts installed** and waits for `document.fonts.ready`.
3. **Freezes the clock** before the app loads.
4. **Disables animations** and hides the caret.
5. Uses **mocked or seeded data**, and blocks third-party content.
6. Waits for an **explicit ready state**, not a timeout.
7. Keeps a threshold that is as **low** as it can be.

## Where Pixsame Fits

[Pixsame](https://pixsame.com) is a visual regression testing tool by FRSource. A good tool cannot make a non-deterministic environment deterministic, but it can make the cause easier to see, so that "this changed" is not just a red blob you have to squint at.

<!-- TODO(pixsame): replace this paragraph with concrete, verified details from the Pixsame repo: how failures are reported, and which diff output helps tell an environment problem (everything shifts a little) from a real change (one region changes). Do not publish without checking facts and the link above. -->

> **[Placeholder]** Add a short, real example here: one failing run caused by a font fallback, showing what the diff output looks like. Source: a Pixsame run on a real project.

## Takeaway

Visual tests earn their reputation for flakiness by being honest: they notice every change in the rendering stack that a functional test ignores. Pin that stack down and they turn into some of the most stable tests you have. Keep the threshold low, and keep your environment boring.
