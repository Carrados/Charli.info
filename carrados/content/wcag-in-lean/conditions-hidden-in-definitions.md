---
title: "Note 3: conditions hidden in definitions"
description: Some of what a WCAG success criterion requires is not in the criterion but in the glossary definition of a term it uses, and a reading of every such definition found 35 conditions in 13 definitions.
date: 2026-12-31
order: 3
byline: Charli-Jo Tyrer
---

This is a research note from [WCAG in Lean](/wcag-in-lean/), a project on Carrados, where I publish my accessibility work. I'm Charli-Jo Tyrer, and the note is non-fiction. It is about what you miss if you read a rule in the Web Content Accessibility Guidelines without following its links to the glossary.

## The claim

Some of what a success criterion requires isn't in the criterion. It is in the glossary definition of a term the criterion uses.

Reading every such definition in [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) found 35 conditions, in 13 definitions, that change when a criterion applies, what counts as meeting it, or what is excepted. 26 of them affect Level A or AA criteria.

This note is labelled **a reading, with every quotation checked by program**. Which conditions count is an editorial judgement. A script checks only that each quotation really is in the definition it is said to come from.

## In plain words

Take 1.4.3 Contrast (Minimum). It applies to "text". The glossary says ["text"](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#dfn-text) is a sequence of characters "expressing something in human language".

So, on this reading, a row of dashes isn't text in WCAG's sense. Nor is an "X" used as a close button. The contrast rule for text doesn't apply to them.

Nothing in the wording of 1.4.3 tells you that. You only find it by following the link.

## What was found

Thirteen terms, each with the criteria that use it and the condition its definition adds.

- **Text** (1.4.3, 1.4.4, 1.4.6, 1.4.12, 2.5.3): it must express something in human language.
- **Non-text content** (1.1.1): character sequences that express no human language count as non-text content, so they need text alternatives.
- **Name** (4.1.2): a name is text, so it too must express something in human language.
- **User interface component** (2.4.11, 2.4.12, 3.2.1, 3.2.2, 4.1.2): what users perceive as a single control.
- **Set of web pages** (2.4.5, 2.4.8, 3.2.3, 3.2.4, 3.2.6): pages that share a common purpose and author.
- **Synchronized media** (1.2.4 to 1.2.8): the definition excepts media that is an alternative for text and is labelled as such. The criteria don't state that exception themselves.
- **Cognitive function test** (3.3.8, 3.3.9): giving your name, e-mail or phone number doesn't count as one. The criteria don't state that.
- **Change of context** (3.2.1, 3.2.2, 3.2.5): it includes changes of content that alter the meaning of the page.
- **Label** (2.4.6, 3.3.2): it must be presented to the user, not only exposed to software.
- **Large scale** (1.4.3, 1.4.6): it includes text of "equivalent size" in Chinese, Japanese and Korean fonts, which isn't given as a number.
- **Pause** (1.4.2, 2.2.2): paused content must stay paused until the user resumes it.
- **Blinking** (2.2.2): it depends on whether the effect is meant to draw attention.
- **Accessibility supported** (2.5.4): it is defined by testing with users' assistive technology.

Sorted by the kind of evidence they call for, 28 of the 35 turn on meaning or perception. One, in 2.5.4, turns on facts about what users' assistive technology supports.

## How it was found and checked

The project's first contrast experiment disagreed with W3C's own test cases on exactly this point. That prompted a sweep.

- For each of the 86 criteria in force, the sweep listed the terms its text links to. That came to 255 uses of 88 terms.
- It read the normative text of each definition, the part conformance is measured against, and recorded any condition of this kind.
- It didn't count a definition that only restates what the criterion already says.
- Every decision is written down term by term, including the 75 terms where nothing was added.
- Each condition is recorded with the term it comes from and a quotation. A script fails if a quotation isn't in that term's definition, or if the criterion doesn't use the term.

## Limits

- Which conditions count as "hidden" is a judgement. Someone else could draw the line elsewhere, and the count would change. The quotations are checked. The judgement isn't.
- Only terms the criterion's own text links to were followed. Conditions reached through a second definition, or through an unlinked word, are mostly not covered. The exception is "name", which was followed through "text".
- Notes and examples were left out, because they aren't normative.
- People who work with WCAG daily know many of these. The point is not that they're unknown. It is that a reader, or a program, working from the criterion's wording alone will miss them.

## Why it matters

Anything that checks a page against the wording of a criterion, without the definitions, is checking a different rule from the one WCAG states. That includes automated tools and formal models. This project's own model did exactly that, and got four of W3C's test cases wrong because of it.

## Who did this, and who has checked it

This was done on 10 December 2026 and written up on 31 December 2026. The work was done by AI agents, [Claude](https://claude.ai/), working to my direction, and reviewed by other AI agents. It has not been peer reviewed. No human expert has checked it line by line. It has not been raised with W3C. If you think a reading is wrong, [open an issue on the repository](https://github.com/Carrados/wcag-lean/issues) and say why.

## More about this

- [Note 3 in full, on GitHub](https://github.com/Carrados/wcag-lean/blob/main/notes/03-conditions-hidden-in-definitions.md): the same finding, with the names of the files and the script.
- [The glossary sweep](https://github.com/Carrados/wcag-lean/blob/main/obligations/GLOSSARY-SWEEP.md): every decision, term by term.
- [obligations.yaml](https://github.com/Carrados/wcag-lean/blob/main/obligations/obligations.yaml): each condition, with its term and its quotation.

## More like this

- [Note 4: “component” in 2.1.2 No Keyboard Trap](/wcag-in-lean/component-in-2-1-2/) is about a word in a criterion that isn't linked to any definition.
- [Note 5: two references for contrast, specified colours or painted pixels](/wcag-in-lean/two-references-for-contrast/) follows another definition, "contrast ratio", into its notes.
- [WCAG in Lean](/wcag-in-lean/) is the project's front page, with its question, where it stands and all six notes.

## About the author

Charli-Jo Tyrer (they/them) is a writer and accessibility thinker, with almost four decades of lived experience of access and assistive technology. [About Carrados](/about/) says more, and [charli.info](https://charli.info/) has their own philosophy.
