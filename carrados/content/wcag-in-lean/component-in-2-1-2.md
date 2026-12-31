---
title: "Note 4: “component” in 2.1.2 No Keyboard Trap"
description: Success Criterion 2.1.2 speaks of "a component of the page" without linking the word to a definition, and a simple page can pass or fail depending on how that word is read.
date: 2026-12-31
order: 4
byline: Charli-Jo Tyrer
---

This is a research note from [WCAG in Lean](/wcag-in-lean/), a project on Carrados, where I publish my accessibility work. I'm Charli-Jo Tyrer, and the note is non-fiction. It is about one word in the keyboard trap rule of the Web Content Accessibility Guidelines, and how much rests on it.

## The claim

Three things about [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/), the W3C Recommendation of 12 December 2024.

1. [Success Criterion 2.1.2 No Keyboard Trap](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#no-keyboard-trap) says that if keyboard focus can be moved to "a component of the page", it can be moved away from that component. The word "component" there is not linked to any definition. WCAG's glossary does define ["user interface component"](https://www.w3.org/TR/2024/REC-WCAG22-20241212/#dfn-user-interface-components): a part of the content that users perceive as a single control for a distinct function. But 2.1.2 doesn't use that term.
2. Whether a simple page passes or fails 2.1.2 can depend on how "component" is read: as each control, or as a group of controls.
3. On its own, 2.1.2 doesn't guarantee that a keyboard user can get back to where they were, or out of a loop. 2.1.1 Keyboard catches some of those cases, not all.

This note is labelled **proved, about a model**. The proofs are about a simplified model of a page. The question they raise is about WCAG's text.

## In plain words

Picture three controls: A, B and C. Tab moves focus from A to B. From then on, Tab moves between B and C, for ever. Nothing returns to A.

- Every control can be reached. So 2.1.1 passes, in this model.
- Focus can always be moved away from A, away from B and away from C. So if each control is a "component", 2.1.2 passes.
- If B and C together are one component, a widget, say, or a dialog, focus can never leave it. Then 2.1.2 fails.

Same page, two readings, opposite results.

## How it was checked

A proof assistant called [Lean](https://lean-lang.org/) checked it. In the Lean file, a page is modelled as a set of focus positions, the component each one belongs to, and where each key moves focus. Lean has checked these statements about that model.

- The three-control page passes both 2.1.1 and 2.1.2 when each control is its own component.
- Once focus has left A, no sequence of keys brings it back.
- With B and C read as one component, the same page has a keyboard trap.
- A different page, where two controls pass focus between themselves and a third can't be reached, passes 2.1.2 but fails 2.1.1. So WCAG as a whole catches that one.
- Two checkers are proved sound. Given a short piece of evidence, one establishes "no trap" and the other establishes "trap", for a page in the model.

The statements hold exactly as written in the Lean file. Whether they say what my English says is for a reader to judge. You can run them yourself: the repository's README has the steps under "Run it".

## Limits

- This is about a model, not about WCAG directly. The model has focus positions and keys. It leaves out time, scripts that rewrite the page, pointer input and the browser's own controls. A real user can always reload the page or use the address bar. So the three-control page is an awkward page, not a prison.
- It isn't a counterexample to WCAG. It shows that the result depends on a reading, and that the text doesn't fix the reading.
- WCAG's [Understanding document for 2.1.2](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html) says the intent is that focus isn't trapped "within subsections of content". That favours the coarser reading, under which the three-control page fails, and it may well settle the question in practice. It wasn't formalised here. And that document is informative: it isn't part of what conformance is measured against.
- Whether the one-way page would bother anyone in real use is not something this note can say.

## Corrections

- The first version of this project, on 10 December 2026, called the second page above, the one with a control that can't be reached, "a gap in the criterion itself". That was withdrawn the same day, after review, because the page fails 2.1.1.
- Until 31 December 2026, the repository's README said WCAG "doesn't define" the word component. That was too loose. WCAG defines "user interface component". 2.1.2 just doesn't use it. The Lean file's own comment had this right. The summary didn't.

## Earlier work

The page model isn't new. It is essentially the Keyboard Focus Flow Graph of Chiou, Alotaibi and Halfond, at the University of Southern California, who use it to detect keyboard failures on real pages. What this note puts beside their model is proof about it, and the point about the word "component". I am not claiming that point is new to the people who write and maintain WCAG.

## Who did this, and who has checked it

This was done on 10 December 2026 and written up, with the second correction above, on 31 December 2026. The work was done by AI agents, [Claude](https://claude.ai/), working to my direction, and reviewed by other AI agents. It has not been peer reviewed. No human expert has checked it line by line. It has not been raised with W3C. If you think it is wrong, [open an issue on the repository](https://github.com/Carrados/wcag-lean/issues) and say why.

## More about this

- [Note 4 in full, on GitHub](https://github.com/Carrados/wcag-lean/blob/main/notes/04-component-in-2-1-2.md): the same finding, with the name of every theorem.
- [Keyboard.lean](https://github.com/Carrados/wcag-lean/blob/main/Wcag/Keyboard.lean): the Lean file with the model, the two pages and the proofs.
- [Related work](https://github.com/Carrados/wcag-lean/blob/main/RELATED-WORK.md): the references for Chiou, Alotaibi and Halfond's work, and what this project borrows from it.

## More like this

- [Note 3: conditions hidden in definitions](/wcag-in-lean/conditions-hidden-in-definitions/) covers "user interface component" where criteria do link to it, and the condition that definition adds.
- [Note 1: one circular definition, “content” and “presentation”](/wcag-in-lean/circular-definition/) is another proved note, about the links between WCAG's definitions.
- [WCAG in Lean](/wcag-in-lean/) is the project's front page, with its question, where it stands and all six notes.

## About the author

Charli-Jo Tyrer (they/them) is a writer and accessibility thinker, with almost four decades of lived experience of access and assistive technology. [About Carrados](/about/) says more, and [charli.info](https://charli.info/) has their own philosophy.
