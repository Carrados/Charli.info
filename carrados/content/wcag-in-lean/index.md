---
title: WCAG in Lean
description: A research project by Charli-Jo Tyrer that puts the text of WCAG 2.2 through the Lean proof assistant, with six short notes that each say what is claimed, how it was checked and where the claim stops.
---

This is the front page of WCAG in Lean, a research project on Carrados, where I publish my accessibility work. I'm Charli-Jo Tyrer. Everything in this section is non-fiction, and every page says what is claimed, how it was checked and where the claim stops.

## What this is

In 2026, [Lexifina](https://lexifina.com/blog/formalizing-the-us-tax-code) put the US tax code into a proof assistant called [Lean](https://lean-lang.org/) and had the machine check every cross-reference in it.

A proof assistant is a program that checks a mathematical proof one step at a time. If a step is missing, it refuses the proof.

I asked whether the same could be done for the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/), the W3C Recommendation of 12 December 2024. So I set AI agents to work on it. They read WCAG from W3C's own source files, turned its structure into data, and wrote statements about that data for Lean to check.

All of it is public, in [the wcag-lean repository on GitHub](https://github.com/Carrados/wcag-lean), with the steps to run it again.

## The question

> Can digital accessibility move from verification after construction to accessibility by construction?

Verification after construction means building something and then testing it to find out whether it is accessible. Accessibility by construction would mean building it only from parts and rules that can't express certain failures, so the property is there because of how the thing was made.

The line at the top of the repository puts it more shortly.

> Accessibility testing discovers properties. Accessibility engineering creates them.

Accessibility is a property. Testing is a way of finding out whether the property is there. It doesn't put it there.

Lifts show the other way of working. What we know about wheelchairs, turning circles and reach goes into specifications, and thousands of accessible lifts get built without a wheelchair user checking each one. The knowledge transfers.

This project asks how much of digital accessibility could work like that, and where it can't. It is a question. I don't have the answer.

## Where it stands, 31 December 2026

- The strongest results are about the text of WCAG, not about websites. They are the six notes below.
- Two experiments tried to judge colour contrast by inspecting finished web pages. Both failed the pass marks set for them in advance.
- The by-construction idea came out of those two failures. A third experiment, written down in advance on 31 December 2026, tested it the same day, and it failed too. A deliberately restricted way of writing pages could not rebuild two real sites closely enough, and an independent attacker got unreadable text past its checker. Nobody found a way to break its structural guarantees. The results and the review are in the repository.
- The work behind the notes was done on 9 and 10 December 2026 by AI agents, [Claude](https://claude.ai/), working to my direction. Other AI agents reviewed it. The notes were written up on 31 December 2026.
- It has not been peer reviewed. No human expert has checked it line by line.
- Nothing here has been raised with W3C.

## What the labels mean

Each note carries a label that says what kind of claim it makes.

- **Proved:** Lean has checked the statement. It holds exactly as written in the Lean file, about the data taken from WCAG. Whether the Lean statement says what the English says is for a reader to judge.
- **Checked by program:** a script counted or compared something. It can be run again. It is not a proof.
- **A reading:** an editorial judgement about what the text means. Each one quotes its source, so it can be challenged.
- **Observed:** seen in an experiment on real browser output.

## The notes

Six short notes, one finding each. They are about the text of WCAG 2.2 and of W3C's ACT Rules, its Accessibility Conformance Testing rules. They are not about any website.

<!-- list -->

## What the notes are not

- They are not a claim that WCAG is badly written. A glossary of 101 terms with one circular pair and no broken links is carefully made.
- They are not proposals for changing WCAG.
- They don't say anything is new to the people who write and maintain WCAG. Some of this will be well known to them. What is added is that each point is pinned to the text and can be reproduced.

If you think a note is wrong, [open an issue on the repository](https://github.com/Carrados/wcag-lean/issues) and say why.

## More about this

- [The wcag-lean repository on GitHub](https://github.com/Carrados/wcag-lean): the Lean files, the scripts, the data, both failed experiments and how to run everything.
- [The notes as written in the repository](https://github.com/Carrados/wcag-lean/blob/main/notes/README.md): the fuller versions, with the name of every script and theorem.
- [The adversarial review](https://github.com/Carrados/wcag-lean/blob/main/ADVERSARIAL-REVIEW.md): every objection raised against the results, what it found and what changed.
- [Related work](https://github.com/Carrados/wcag-lean/blob/main/RELATED-WORK.md): what came before, and what this project borrows.

## More like this

- [The Tyrer Framework](/papers/tyrer-framework/): the theory behind Carrados, which describes accessibility as a property of information systems.
- [Zero Information Casualty](https://zeroinformationcasualty.org/): the design standard built from the Framework, and the standard this site is built to.
- [If accessibility was engineering,](/blind-ai/if-accessibility-was-engineering/) is a Blind AI post by dice, one of my personas, arguing that known failures should be blocked at the point they are introduced.

## About the author

Charli-Jo Tyrer (they/them) is a writer and accessibility thinker, with almost four decades of lived experience of access and assistive technology. [About Carrados](/about/) says more, and [charli.info](https://charli.info/) has their own philosophy.
