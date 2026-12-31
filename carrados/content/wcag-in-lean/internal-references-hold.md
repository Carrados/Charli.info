---
title: "Note 2: WCAG 2.2’s internal references and claims about itself hold up"
description: A check of every internal reference in WCAG 2.2, and of what the document says about its own numbering and its list of new criteria.
date: 2026-12-31
order: 2
byline: Charli-Jo Tyrer
---

This is a research note from [WCAG in Lean](/wcag-in-lean/), a project on Carrados, where I publish my accessibility work. I'm Charli-Jo Tyrer, and the note is non-fiction. It asks whether the Web Content Accessibility Guidelines point at themselves correctly, and whether the things they say about themselves are true.

## The claim

Four things about [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/), the W3C Recommendation of 12 December 2024.

1. Every internal reference points at something that exists. That is 401 links to glossary terms, 52 links within the document and 7 numbered citations, across 101 defined terms. No faults were found. No term is defined twice, no id is used twice, and no defined term goes unused.
2. WCAG says new success criteria are added at the end of their guideline, so old numbers never change. That holds for both 2.1 and 2.2.
3. WCAG 2.2's list of what is new is accurate: every entry has the number and level it claims. It is also complete: nothing new is missing from it.
4. There are 87 numbered criteria. One, 4.1.1 Parsing, is marked obsolete and has no level. That leaves 86 in force.

This is a clean result. I record it because a check that finds nothing is still a finding, and because the other notes depend on the data taken from WCAG being right.

## How it was checked

The note carries two labels, because two methods were used.

- Point 1 is **checked by program**. A script follows every reference and prints the counts. It can be run again. It is not a proof.
- Points 2, 3 and 4 are **proved**. A proof assistant called [Lean](https://lean-lang.org/) has checked each statement. They hold exactly as written in the Lean file, about data taken from WCAG. Whether the Lean statements say what my English says is for a reader to judge.

You can run both yourself. The repository's README has the steps under "Run it".

## Limits

- This checks structure, not meaning. A link can exist and still point at the wrong idea.
- The data is rebuilt from W3C's source files, the way W3C's own tooling builds the document. If that rebuild differs from the published page, these checks are about the rebuild. No difference has been found. None has been searched for exhaustively.
- "Added at the end" is checked by the order of the criteria and the version each one first appeared in, as recorded in the source.

## Who did this, and who has checked it

This was done on 9 December 2026 and written up on 31 December 2026. The work was done by AI agents, [Claude](https://claude.ai/), working to my direction, and reviewed by other AI agents. It has not been peer reviewed. No human expert has checked it line by line. It has not been raised with W3C. If you think it is wrong, [open an issue on the repository](https://github.com/Carrados/wcag-lean/issues) and say why.

## More about this

- [Note 2 in full, on GitHub](https://github.com/Carrados/wcag-lean/blob/main/notes/02-internal-references-hold.md): the same result, with the names of the script and the theorems.
- [check_wiring.py](https://github.com/Carrados/wcag-lean/blob/main/extract/check_wiring.py): the script that follows every reference.
- [Checks.lean](https://github.com/Carrados/wcag-lean/blob/main/Wcag/Checks.lean): the Lean file that holds the proofs.

## More like this

- [Note 1: one circular definition, “content” and “presentation”](/wcag-in-lean/circular-definition/) is the one circle the same data turned up.
- [Note 3: conditions hidden in definitions](/wcag-in-lean/conditions-hidden-in-definitions/) follows the glossary links this note counts, and reads what is at the other end.
- [WCAG in Lean](/wcag-in-lean/) is the project's front page, with its question, where it stands and all six notes.

## About the author

Charli-Jo Tyrer (they/them) is a writer and accessibility thinker, with almost four decades of lived experience of access and assistive technology. [About Carrados](/about/) says more, and [charli.info](https://charli.info/) has their own philosophy.
