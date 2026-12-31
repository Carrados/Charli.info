---
title: "Note 6: ACT’s “highest possible contrast” passes text that can’t be read"
description: A minimal example of a limit that W3C's ACT rule for text contrast discloses itself, in which one contrasting pixel behind a character is enough for the rule to pass it.
date: 2026-12-31
order: 6
byline: Charli-Jo Tyrer
---

This is a research note from [WCAG in Lean](/wcag-in-lean/), a project on Carrados, where I publish my accessibility work. I'm Charli-Jo Tyrer, and the note is non-fiction. It is about what a pass from an automated contrast check does and doesn't tell you, using a limit that the rule's own authors state openly.

## The claim

W3C's ACT rule for text contrast, [Text has minimum contrast](https://www.w3.org/WAI/standards-guidelines/act/rules/afw4f7/), passes a character if the "highest possible contrast" between its foreground colours and its background colours meets the threshold.

When the background isn't one flat colour, a single contrasting pixel behind a character is enough to pass it, even if the rest of the character has almost no contrast.

ACT stands for Accessibility Conformance Testing. ACT Rules are W3C's written test rules. They are not part of the Web Content Accessibility Guidelines, WCAG.

This is not a hidden flaw. The rule says so itself, and this note only gives a small example of it. The note is labelled **observed**: it was seen in an experiment on real browser output.

## In plain words

Black text on a near-black background, hex 222, has a contrast of about 1.3 to 1. Nobody can read it.

Now draw one thin white line, one pixel high, through the middle of the line of text. Every character now has some white behind it. Black against white is 21 to 1.

So, read literally, every character passes.

## How it was checked

- ACT defines "highest possible contrast" as the highest contrast ratio between two sets of colours, taking the darkest of one against the brightest of the other. It was read from the rule's source at a fixed version, commit 72ae720 of W3C's ACT Rules repository.
- The rule's own Background section says that passing the rule does not mean the text has sufficient colour contrast. It says there is "no clear method" for judging legibility when only some pixels contrast enough.
- A reviewing agent wrote the striped page as an attack on the project's second contrast model. The model's verdict on it was "passed", as ACT's definitions require.

You can check it yourself. Open the page in a browser. Then work the rule through by hand: the background colours behind each character include white, the foreground is black, and the highest possible contrast is 21 to 1.

## Limits

- ACT says plainly that a pass under this rule doesn't establish that the criterion is met. The rule is designed to find definite failures: if even the best case is below the threshold, the text certainly fails.
- The example is artificial. How often real pages pass this way isn't known.
- It concerns the ACT rule, not WCAG. WCAG itself doesn't say how to measure contrast over a background that isn't one colour, and [Note 5](/wcag-in-lean/two-references-for-contrast/) is about that.

## Why it matters

It is a precise instance of a general point. For most rules, "the automated check passed" means "no failure was found". It doesn't mean "the requirement is met".

This project broke WCAG 2.2's Level A and AA criteria down into 234 separate obligations. That breakdown is an editorial reading. Against W3C's ACT data, and counting ACT's proposed rules as well as its approved ones, automated rules can show a failure for 25 of the 234, and can establish that the obligation is met for 3.

## Who did this, and who has checked it

This was observed on 10 December 2026 and written up on 31 December 2026. The work was done by AI agents, [Claude](https://claude.ai/), working to my direction, and reviewed by other AI agents. It has not been peer reviewed. No human expert has checked it line by line. It has not been raised with W3C. If you think it is wrong, [open an issue on the repository](https://github.com/Carrados/wcag-lean/issues) and say why.

## More about this

- [Note 6 in full, on GitHub](https://github.com/Carrados/wcag-lean/blob/main/notes/06-highest-possible-contrast.md): the same example, with the file names for each piece of evidence.
- [The striped page](https://github.com/Carrados/wcag-lean/blob/main/experiments/contrast2/attack-pages/a10-hpc-stripe.html): the source of the page described above.
- [The review of Experiment 2](https://github.com/Carrados/wcag-lean/blob/main/experiments/contrast2/REVIEW.md): the page and the verdict are under objection 4.
- [The measurement report](https://github.com/Carrados/wcag-lean/blob/main/reports/measurement.md): where the 25 and the 3 come from, with their denominators.

## More like this

- [Note 5: two references for contrast, specified colours or painted pixels](/wcag-in-lean/two-references-for-contrast/) asks what a contrast ratio is measured between in the first place.
- [Note 3: conditions hidden in definitions](/wcag-in-lean/conditions-hidden-in-definitions/) is about another way a check can end up testing a different rule from the one WCAG states.
- [WCAG in Lean](/wcag-in-lean/) is the project's front page, with its question, where it stands and all six notes.

## About the author

Charli-Jo Tyrer (they/them) is a writer and accessibility thinker, with almost four decades of lived experience of access and assistive technology. [About Carrados](/about/) says more, and [charli.info](https://charli.info/) has their own philosophy.
