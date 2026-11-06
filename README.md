# ALTO Schema Documentation

This is the reference documentation for the **ALTO (Analyzed Layout and Text Object)** XML schema,
covering every published version from **1.0 through 4.4**.

It is intended to become the canonical, single-source-of-truth replacement for the current
['altoxml/documentation/wiki'](https://github.com/altoxml/documentation/wiki), as agreed in principle
by the ALTO Editorial Board (see the 2026-08-31 board meeting minutes, agenda items 6 & 7, and the
companion ['Work Plan'](https://github.com/altoxml/schema/issues/91) in the parent folder).

> **Status: first draft, for board review.** This set was generated directly from the schema files (element/attribute names, cardinalities, types and the
> annotation text the schema authors wrote themselves), cross-checked against the schemas' own
> embedded change-history comments and the official site at
> [loc.gov/standards/alto](https://www.loc.gov/standards/alto/). It has **not yet** been manually
> reviewed by board members (work-plan task T1.2) and samples have not yet been produced
> (workstream WS3) — see the placeholders throughout.

## How this documentation is organized

| Folder | Contents |
|---|---|
| [`versions/`](versions/README.md) | One page per schema version (1.0, 1.1, 1.2, 1.3, 1.4, 2.0, 2.1, 3.0, 3.1, 4.0, 4.1, 4.2, 4.3, 4.4): metadata, namespace, what changed to reach it, full document structure tree, and the list of elements it defines. |
| [`elements/`](elements/README.md) | One page per distinct element, documented **once** regardless of how many versions it appears in, with per-version presence/attribute/child tables and call-outs where behavior differs across versions. Per-version pages link here instead of duplicating definitions. |
| [`changes/`](changes/README.md) | One page per version-to-version transition (e.g. `1.3 -> 1.4`, `4.3 -> 4.4`), each combining the schema's own narrative change notes with an automatically computed structural diff (elements/attributes added, removed, or changed), plus a placeholder for migration guidance. |
| [`samples/`](samples/README.md) | Placeholder for worked samples (image + ALTO XML). Format (synthetic vs. real images, static vs. interactive viewer) is still an open board decision; every other page links here where a sample will eventually go. |

## Quick links

- Latest version: [ALTO 4.4](versions/alto-4-4.md)
- [Full version list](versions/README.md)
- [Element & attribute reference (A-Z)](elements/README.md)
- [Version change history](changes/README.md)
- Source schemas: official schema files published at <https://www.loc.gov/standards/alto/> (from 1.0 to 4.4)
- Official site: <https://www.loc.gov/standards/alto/>
- Official GitHub org: <https://github.com/altoxml>
- Board meeting minutes: <https://github.com/altoxml/board/tree/gh-pages/minutes>

## Sources used

1. The fourteen official schema files published by the Library of Congress (`alto-1-0.xsd` ... `alto-4-4.xsd`) — the authoritative
   structure, types, cardinalities and inline documentation for every version.
2. Each schema file's own embedded change-history comments, which record, in the authors' own words,
   what changed at every version bump from 1.0 through 4.4.
3. The official LOC ALTO standards page, for canonical schema URLs and the version/namespace policy.
4. The `altoxml` GitHub organization and board meeting minutes, for governance context (see the
   work plan for details); no board-specific prose has been invented — anything not sourced from the
   schemas themselves is marked as a placeholder.

## What is deliberately *not* done yet

Per the work plan, the following are out of scope for this first pass and are left as explicit
placeholders rather than invented content:

- Sample ALTO files and images (workstream WS3) and the "attach a sample to every element" pass (WS4).
- "How to..." cookbook articles for specific use cases (workstream WS5).
- The dialects/profiles registry (Transkribus, BNF, etc. — workstream WS6).
- Manual correction/validation of the automatically generated text against the XSDs by board members
  (task T1.2) and the cross-version consistency pass (task T1.3).

## Licensing

The ALTO schemas themselves are distributed by the Library of Congress under
**CC BY-SA 4.0** (as stated in the 4.x schema headers). This documentation inherits the same
licensing intent pending formal board ratification.

---
See also: [`Work plan`](<https://github.com/altoxml/schema/issues/91>) for the full task breakdown and open decisions this documentation set is part of.
