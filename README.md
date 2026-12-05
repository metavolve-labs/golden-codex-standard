# Golden Codex record schema

The Golden Codex is a proposed standard for a record that travels with an image: who made it and how, what rights its author declares, where it came from, and an optional free text from the artist (the soul whisper). The standard is stewarded by the Aeternum Foundation, a California non-profit.

## The current version: 1.2.0

Version 1.2.0 was ratified on 2026-11-24. Its files are in the folder [`1.2.0/`](1.2.0/). They are the same bytes the Foundation publishes at https://aeternumfoundation.org/schema/, and each file's sha256 is listed on that page so any copy can be checked.

The files in `1.2.0/` are never edited. A correction is a new version.

## One record, three sizes

- **Full record** (`1.2.0/schemas/full.schema.json`): the canon. It records the version, an identifier, the title, the image's fingerprint, and who made the work and how.
- **Label** (`1.2.0/schemas/label.schema.json`): what a browser, shop or agent can read without a second request.
- **Pointer** (`1.2.0/schemas/pointer.schema.json`): small enough for a thumbnail; it carries the full record's fingerprint, so it can lead back only to the record it was made from.

A label and a pointer are generated from the full record by rule, never written by hand. A smaller size carries fewer statements, never stronger ones.

## How to read it

1. Start with `1.2.0/SPEC.md`: the rules a schema file cannot hold (canonical bytes, the Soulmark fingerprint of a record and of an image, how labels and pointers are generated, how a reader decides what to show).
2. Open an example in `1.2.0/examples/`. There are four works (minimal, AI-made, public-domain reproduction, re-inscription), each at all three sizes.
3. Read the schema for the size you need in `1.2.0/schemas/`.
4. Run the tests yourself:

   ```
   cd 1.2.0
   python3 build.py .
   ```

   At 1.2.0 the build prints: `full examples valid 4/4 | projections valid, resolving clean and repeatable 8/8 | must-reject 44/44 | rule checks 34/34` and `ALL AS EXPECTED`.

`1.2.0/image_soulmark.py` is the reference program for the image fingerprint, defined for JPEG and PNG; `1.2.0/tests/images/` holds its test images and expected values.

## What is not finished

- The schema's own address answers when the standard is published.
- The image fingerprint is defined for JPEG and PNG only; WebP, AVIF, TIFF and HEIF are not yet defined.
- The change process (who may propose, who decides, how errata are published) is not written yet.
- The terms on which the schema may be implemented without charge are being drafted.
- No independent implementation exists. A standard needs at least two.

## Rights

The text of the specification, and the schema, example and test files, are published under the Creative Commons Attribution 4.0 International licence (see `LICENSE`). An implementation of the schema needs no attribution.

The two reference programs, `1.2.0/build.py` and `1.2.0/image_soulmark.py`, are software, and are also offered under the Apache License, Version 2.0 (see `LICENSE-APACHE-2.0.txt`).

Parts of the wider system are patent pending. The terms of a royalty-free commitment covering what is necessary to implement the record format are being drafted; until they are published, nothing here is a patent licence.

"Golden Codex", "Aeternum" and "Aeternum Foundation" are names of the project and of the Foundation. The licence covers the text and the files, not the names. Anyone may say that their software reads or writes the Golden Codex record schema.

## Take part

See `CONTRIBUTING.md`. Questions and ideas are welcome in Discussions; a proposed change uses the change-proposal form under Issues.
