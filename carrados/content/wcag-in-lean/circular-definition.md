---
title: "Note 1: one circular definition, “content” and “presentation”"
description: WCAG 2.2's glossary defines "content" and "presentation" each with a link to the other, and that is the only circle among the links between its 101 definitions.
date: 2026-12-31
order: 1
byline: Charli-Jo Tyrer
---

This is a research note from [WCAG in Lean](/wcag-in-lean/), a project on Carrados, where I publish my accessibility work. I'm Charli-Jo Tyrer, and the note is non-fiction. It is about the glossary of the Web Content Accessibility Guidelines, and whether its definitions ever go round in a circle.

## The claim

In the glossary of [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/), the definition of "content" links to "presentation", and the definition of "presentation" links to "content". That is the only circle. Leave out that one link, and every chain of definitions comes to an end.

This note is labelled **proved**. That means a proof assistant called [Lean](https://lean-lang.org/) has checked the statement. It holds exactly as written in the Lean file, about data taken from WCAG. Whether the Lean statement says what my English says is for a reader to judge.

## In plain words

WCAG defines ["content"](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#dfn-content) as what is to be communicated to the user, including the code or markup that defines its structure, presentation and interactions. It defines ["presentation"](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#dfn-presentation) as the rendering of the content in a form users can perceive.

Each definition leans on the other. No other pair of the 101 defined terms does this, and no longer loop does either.

## How it was checked

- A script reads the glossary from W3C's own source files. It records every link from one term's definition to another term.
- Lean checks a first statement about those links: both exist, from "content" to "presentation" and back again.
- Lean checks a second statement: no chain of definition links, leaving out the one from "presentation" to "content", ever returns to where it started.
- The second proof gives every term a rank, and shows that every other link goes strictly downhill. A walk that only goes downhill can't come back to where it began.

You can run it yourself. The repository's README has the steps under "Run it", and the last step makes Lean check both statements again.

## Limits

- Only links count. If a definition uses a word without linking it, that use isn't seen.
- Only the normative text of each definition counts, the part conformance is measured against. Links inside notes and examples are recorded separately and left out.
- A circular pair is normal in an ordinary dictionary, and readers cope. It matters for formal work, where one of the two terms has to be taken as a starting point and not defined by the other.
- This says nothing about whether either definition is unclear in practice.
- I am not claiming this is new. A search of the web and arXiv, recorded in the repository, found no earlier report of it. That search didn't cover paywalled databases, or W3C's issue tracker in full.

## Who did this, and who has checked it

This was found on 9 December 2026 and written up on 31 December 2026. The work was done by AI agents, [Claude](https://claude.ai/), working to my direction, and reviewed by other AI agents. It has not been peer reviewed. No human expert has checked it line by line. It has not been raised with W3C. If you think it is wrong, [open an issue on the repository](https://github.com/Carrados/wcag-lean/issues) and say why.

## More about this

- [Note 1 in full, on GitHub](https://github.com/Carrados/wcag-lean/blob/main/notes/01-circular-definition.md): the same finding, with the names of the script and the theorems.
- [Checks.lean](https://github.com/Carrados/wcag-lean/blob/main/Wcag/Checks.lean): the Lean file that holds both proofs.
- [The wcag-lean repository](https://github.com/Carrados/wcag-lean): everything else, and how to run it.

## More like this

- [Note 2: WCAG 2.2’s internal references and claims about itself hold up](/wcag-in-lean/internal-references-hold/) uses the same data to check every internal reference in the document.
- [Note 3: conditions hidden in definitions](/wcag-in-lean/conditions-hidden-in-definitions/) looks at what else the glossary is carrying.
- [WCAG in Lean](/wcag-in-lean/) is the project's front page, with its question, where it stands and all six notes.

## About the author

Charli-Jo Tyrer (they/them) is a writer and accessibility thinker, with almost four decades of lived experience of access and assistive technology. [About Carrados](/about/) says more, and [charli.info](https://charli.info/) has their own philosophy.
