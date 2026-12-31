---
title: "Note 5: two references for contrast, specified colours or painted pixels"
description: W3C's own documents point at two different things a contrast ratio can be measured between, the colours an author specifies and the pixels a browser paints, and WCAG's normative text settles neither.
date: 2026-12-31
order: 5
byline: Charli-Jo Tyrer
---

This is a research note from [WCAG in Lean](/wcag-in-lean/), a project on Carrados, where I publish my accessibility work. I'm Charli-Jo Tyrer, and the note is non-fiction. It is about colour contrast, and a question that comes before any measurement: contrast between what, exactly?

## The claim

There are two different things a contrast ratio can be measured between, and W3C's own documents point at both.

1. **Specified colours.** In [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/), the notes to the definition of ["contrast ratio"](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#dfn-contrast-ratio) say contrast is measured against the "specified background", that it can be evaluated with anti-aliasing turned off, and that conformance should be evaluated for the colour pairs specified in the content.
2. **Painted pixels.** W3C's ACT rule for text contrast, [Text has minimum contrast](https://www.w3.org/WAI/standards-guidelines/act/rules/afw4f7/), defines the foreground as the pixels of a character that change colour when the text colour is changed. It says this includes anti-aliased pixels.

On the same page, the two can give different answers. And the normative text of WCAG, the part conformance is measured against, settles neither.

ACT stands for Accessibility Conformance Testing. ACT Rules are W3C's written test rules. They are not part of WCAG.

This note is labelled **a reading, plus an observation**. The reading is of the two documents. The observation is a measurement in a browser.

## In plain words

When a browser draws small text, it smooths the edge of each letter by blending it with the background. That is anti-aliasing. So the pixels on screen are mostly paler than the colour the author asked for.

Measure the colours the author wrote, and you get one ratio. Measure the pixels, and you get a lower one.

Here is an example from the review of the project's first experiment. Take grey text, hex 767676, on white, at 16 pixels. By the specified colours it is 4.54 to 1, which passes the 4.5 to 1 threshold. Measured on the painted pixels of the worst character, the reviewing agent got 4.23 to 1, which doesn't.

There is a second problem. "The specified background" stops being a single colour as soon as the background is a gradient, an image, or several layers with transparency. WCAG's notes don't say what the reference is then. ACT fills the gap with its own definitions, and [Note 6](/wcag-in-lean/highest-possible-contrast/) is about what they let through.

## How it was checked

- The WCAG passages are in the glossary entry for "contrast ratio".
- The ACT definitions are "Foreground Colors Of Text" and "Background Colors Of Text", read from the rule's source at a fixed version, commit 72ae720 of W3C's ACT Rules repository.
- The measurements were made by drawing W3C's own test cases in a browser and reading the pixels. Across those test cases, the pixel method's ratio for the worst character was as low as 0.735 of the specified-colour ratio. The median was 0.966.

## Limits

- The WCAG passages are notes. Notes are informative, not normative. The normative definition is only the formula. So, strictly, the normative text doesn't say which colours go into the formula at all.
- The pixel measurements come from one browser, headless Chrome on Linux, with one set of fonts and one anti-aliasing setting. Other set-ups will give other numbers.
- ACT rules are W3C's test rules, not part of WCAG. ACT doesn't claim its definitions are WCAG's.
- Practitioners know that anti-aliasing lowers measured contrast. This note adds only that the two W3C sources can be set side by side, with a concrete case where they disagree at the threshold.

## Why it matters

A checker has to choose a reference before it can be right or wrong. Two tools that choose differently will disagree on borderline text, and both can point to a W3C document.

For anyone trying to establish that text has enough contrast, the specified-colour reading has a practical advantage. It is fixed by what the author wrote, and it doesn't depend on a particular screen.

## Correction

Earlier summaries of this project said that WCAG measures specified colours and not painted pixels. That was too neat, and it is withdrawn. The accurate statement is the one above: WCAG's notes point to specified colours, ACT's rule measures pixels, and the normative text settles neither.

## Who did this, and who has checked it

This was done on 10 December 2026 and written up on 31 December 2026. The work was done by AI agents, [Claude](https://claude.ai/), working to my direction, and reviewed by other AI agents. It has not been peer reviewed. No human expert has checked it line by line. It has not been raised with W3C. If you think it is wrong, [open an issue on the repository](https://github.com/Carrados/wcag-lean/issues) and say why.

## More about this

- [Note 5 in full, on GitHub](https://github.com/Carrados/wcag-lean/blob/main/notes/05-two-references-for-contrast.md): the same finding, with the file names for each piece of evidence.
- [The review of Experiment 1](https://github.com/Carrados/wcag-lean/blob/main/experiments/contrast/REVIEW.md): the measurements are under objection 4.
- [The wcag-lean repository](https://github.com/Carrados/wcag-lean): both contrast experiments, which failed, and how to run them.

## More like this

- [Note 6: ACT’s “highest possible contrast” passes text that can’t be read](/wcag-in-lean/highest-possible-contrast/) takes the same ACT rule and a background that isn't one colour.
- [Note 3: conditions hidden in definitions](/wcag-in-lean/conditions-hidden-in-definitions/) shows what the contrast rule's word "text" turns out to mean.
- [WCAG in Lean](/wcag-in-lean/) is the project's front page, with its question, where it stands and all six notes.

## About the author

Charli-Jo Tyrer (they/them) is a writer and accessibility thinker, with almost four decades of lived experience of access and assistive technology. [About Carrados](/about/) says more, and [charli.info](https://charli.info/) has their own philosophy.
