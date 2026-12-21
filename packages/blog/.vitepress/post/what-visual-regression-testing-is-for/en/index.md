---
description: >-
    A visual test can prove that nothing visibly changed that you did not
    intend. It proves nothing else. Here is what that means in practice, why
    "update snapshots" turns into a reflex, and how to review a diff properly.
head:
    - - meta
      - name: keywords
        content: >-
            visual regression testing, screenshot testing, snapshot review, pixel
            diff, pixelmatch, code review, baseline images
image:
    src: /post/what-visual-regression-testing-is-for/splash.webp
    alt: 'A screenshot diff of a dashboard page with changed pixels marked in red and yellow'
author: frs
---

# What Visual Regression Testing Is Really For

In my experience, the most common thing a team does with a failing visual test is run the "update snapshots" command. It's not a verdict, it's a reflex. The diff goes red, someone skims a PNG for two seconds, the baseline gets overwritten, and the build goes green again.

I have done this myself, more often than I'd like to admit. This post is about why it happens, and what a visual test is actually able to tell you once you stop treating it as a gate to get past.

_Everything below is my own experience, not data about "most teams". The two examples are real: I built the pages, took the screenshots and ran the diff for this post._

## What a visual test can prove

A visual test makes exactly one claim: **nothing visibly changed that you did not intend.**

That's a narrower promise than "the UI is correct". The baseline is simply a picture of what you accepted last time. The test compares today's picture with it and tells you where they differ. Whether yesterday's picture was right is not something it knows.

It's still worth having. It catches the CSS tweak that quietly moved a button in a page you never opened, the dependency bump that changed a font weight, the refactor that was supposed to be a no-op. These are exactly the changes that human review misses, because nobody looks at what a diff did _not_ touch.

## What it cannot prove

This is the part people tend to skip. A visual test says nothing about:

- **Correctness.** If the baseline shows the wrong total, the test happily protects the wrong total.
- **Accessibility.** Pixels do not carry roles, names, focus order or contrast intent.
- **Behaviour.** A screenshot is a still image. It has no idea what a click does.

Let me show the second and third with a real example.

### A regression a pixel diff cannot see

I made a tiny checkout page with a "Pay now" button. The "after" version differs from the "before" in one way: the `<button type="button">` became a `<div>` with the same CSS class.

    <!-- before -->
    <button class="btn" type="button" onclick="pay()">Pay now</button>

    <!-- after -->
    <div class="btn">Pay now</div>

I captured both pages in a headless Chromium (700×420 viewport) and compared them with [pixelmatch](https://github.com/mapbox/pixelmatch) 7.1.0, `threshold: 0.1`.

The result: **0 differing pixels out of 294,000 (0.00%).** The test passes. Here is the "after" page, which looks exactly like the "before":

![The checkout page after the change: an order card and a blue "Pay now" button](/post/what-visual-regression-testing-is-for/a-after.webp)

But the browser's accessibility tree sees it differently. Before:

    - button "Pay now"

After:

    - generic: Pay now

The button is no longer a button. It can't be reached with the keyboard, it isn't announced as a control by a screen reader, and the click handler is gone. A user who can see the page would never notice. A visual test couldn't either, and it was never going to.

So pair it with other tests: a role-based assertion (`getByRole('button', { name: 'Pay now' })`), a real click-through, an accessibility check. Each covers what the others can't.

### A diff that looks scary but is harmless

The opposite case: a diff that looks like a disaster. I made a small dashboard page with a heading and a stack of cards, then changed one thing: `margin-top: 1px` on the `<h1>`. One pixel.

Same setup, same pixelmatch options. Result: **7,884 differing pixels out of 294,000 (2.68%).** Here is the baseline, the new screenshot and the diff:

![The dashboard baseline: a heading and a stack of cards](/post/what-visual-regression-testing-is-for/b-before.webp)

![The same dashboard after a 1px margin-top on the heading](/post/what-visual-regression-testing-is-for/b-after.webp)

![Pixelmatch diff: the heading and every text line and card border below it are marked in red and yellow](/post/what-visual-regression-testing-is-for/b-diff.webp)

That diff looks like the whole page broke. Every text line and every card border is marked. In reality, a single heading moved down by one pixel and pushed everything under it. Whether that's harmless depends on your intent. If you meant it, fine. If it came from a drive-by edit, it's a very noisy way to learn about it.

The tool isn't wrong here. The size of a diff tells you almost nothing about how serious the change is. A one-pixel margin lights up 2.68% of the page, while the broken button lit up 0%.

## Why "update snapshots" becomes a reflex

I think there are three reasons.

1. **The cost is asymmetric.** Updating takes one command. Understanding a diff takes minutes. Under deadline pressure, one of those wins every time.
2. **Noise trains you.** Every false alarm (font rendering differences between machines, a timestamp, an animation caught mid-frame) teaches you that red usually means nothing. Once that is your prior, you stop looking.
3. **Big diffs are unreadable.** The 1px example above is a mild case. When a shared component changes, forty screenshots go red at once, and nobody reviews forty images carefully.

Nobody is being lazy here. It's what happens when reviewing hurts more than skipping. "Try harder" won't fix that; making review cheaper will.

## How to review a diff well

### Look at the right things

A visual diff is a question: _is every highlighted region something I meant to change?_ I go through it in this order:

- **Start with the intent.** Read the PR title and description before the images. If you don't know what should have changed, you can't judge what did.
- **Find the cause of the largest region first.** In the dashboard example, one shifted heading explains everything. Find that, and the rest of the red is consequence.
- **Then look for what doesn't fit.** After you account for the obvious cause, anything left over is the interesting part.
- **Check the unchanged areas too.** A diff that touches a page you didn't expect is a signal on its own.

### Keep baseline updates reviewable

Treat updated baselines as code that needs review, not as build output.

- **Commit baselines with the change that caused them,** in the same PR, so the reviewer sees cause and effect together.
- **One intentional change per baseline update.** If a PR changes a spacing token and a font, the diff has two causes and no one can tell which red belongs to which.
- **Keep PRs small.** A small PR produces a small diff, and a small diff can actually be read. This is the single most effective thing I know.
- **Never mix a baseline refresh with a refactor.** Updating the baseline "just to get green" while you change unrelated code is how regressions get approved by accident.
- **Say why in the description.** One sentence like "heading margin intentionally reduced, all cards shift 1px" turns a wall of red into a checkable claim.

### Fix the noise, don't learn to ignore it

If a test fails for reasons nobody can explain, that is a determinism problem and it deserves its own fix. Pin the environment, disable animations, wait for fonts. A suite that only fails when something really changed is one that people will read.

## So what is it for?

Visual regression testing is a **change detector**. It tells you, cheaply and exhaustively, that something looks different. It does not decide whether the difference is good. That decision is still yours, and it is only as good as the attention you give the diff.

Used that way, it's a safety net for the changes nobody was looking at. Used as a rubber stamp, it's a slower way of doing nothing.

If you want a vendor-neutral explanation of how image diffing, baselines and flaky screenshots work, [visual-regression.dev](https://visual-regression.dev) is a good place to start.

_Disclosure: I'm also behind [Pixsame](https://pixsame.com), a visual testing tool with Cypress and Playwright plugins. Nothing in this post depends on it; the examples above used plain pixelmatch._
