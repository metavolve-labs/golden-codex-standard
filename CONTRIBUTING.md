# Contributing to the Golden Codex record schema

This is a proposed standard, not a finished answer. Read the schema, inspect the examples, run the tests and tell us where the record becomes unclear, incomplete or untrue.

Agreement is not a condition of entry. A useful contribution may be a correction, a failing example, an implementation in another language, a museum workflow the schema cannot yet hold, or a reason a field should not exist.

## Where to start

- **A question, an idea, or something you are unsure about:** open a thread in Discussions.
- **A proposed change to the standard:** open an issue with the change-proposal form. Name the field, the problem, a concrete record that exposes it, and the smallest change that resolves it.
- **An implementation:** publish the result, failures included, so another implementation can reproduce it. Tell us in Discussions and we will link to it.

## The released files do not change

The files in `1.2.0/` are the ratified version. They are not edited, and a pull request that edits them will not be merged. A correction is a new version: an accepted proposal is carried into the next version's folder, with its own examples, tests and hashes.

A pull request is welcome for anything outside a released version folder, such as this guide or the README, and for a failing example or test case attached to a change proposal.

## How a change is decided

The rules for deciding a change (who may propose, who decides, how dissent is recorded, how errata are published) are not written yet. They are on the standard's list of what is not finished, and they will be published here. Until then, proposals stay open and visible, and nothing is decided in private.

## Before you send

- Run `python3 build.py .` inside `1.2.0/` and say what you saw.
- If your point needs a record, attach the smallest JSON record that shows it.
- Do not post personal data about a living artist. The standard names a living person only at their own request.

## Licence of contributions

The text and files of this standard are published under Creative Commons Attribution 4.0 International (`LICENSE`). By contributing text or files, you agree they may be published under the same licence.
