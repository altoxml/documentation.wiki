# ALTO Version Change History

Chronological history of the ALTO schema, one entry per released version, each linking to a detailed transition document.
Structural diffs (added/removed/changed elements and attributes) are computed from the schemas themselves; narrative summaries are taken from the schema files' own change-history comments.

| Transition | Date | Summary |
|---|---|---|
| [1.4 -> 2.0](1-4-to-2-0.md) | 2010-01-11 | First version maintained by the Library of Congress. Moves ALTO to an LC-based namespace and rolls back an unapproved 2.0-alpha draft to the 1.4 content model. |
| [2.0 -> 2.1](2-0-to-2-1.md) | 2014-02-20 | Backward-compatible refinement of 2.0: tightens numeric attribute types, introduces the Tags mechanism, and adds language/correction attributes at more levels. |
| [2.1 -> 3.0](2-1-to-3-0.md) | 2014-08-01 | First major (breaking) version bump under the new versioning policy: anonymous types were converted to named, reusable complex/simple types, and the namespace changed to ns-v3. |
| [3.0 -> 3.1](3-0-to-3-1.md) | 2016-01-01 | Non-breaking refinement of 3.0: adds optional Shape (polygon/ellipse/circle) geometry to text-bearing elements and clarifies ROTATION semantics. |
| [3.1 -> 4.0](3-1-to-4-0.md) | 2018-01-01 | Major version: new namespace (ns-v4), CC BY-SA 4.0 licensing, glyph-level (character) description, and a generalized Processing/processingStep model replacing OCRProcessing. |
| [4.0 -> 4.1](4-0-to-4-1.md) | 2019-05-01 | Patch release: fixes to the 4.0 Processing model and completion of PROCESSINGREFS coverage. |
| [4.1 -> 4.2](4-1-to-4-2.md) | 2020-07-01 | Small non-breaking refinement: multi-point BASELINE, optional FONTSIZE, and a new strikethrough font style. |
| [4.2 -> 4.3](4-2-to-4-3.md) | 2022-05-01 | Adds explicit, inline-direction-aware reading order (ReadingOrder/OrderedGroup/UnorderedGroup/ElementRef) alongside the legacy IDNEXT mechanism, and bidirectional text support (BASEDIRECTION). |
| [4.3 -> 4.4](4-3-to-4-4.md) | 2023-03-01 | Latest published release: page-level language and rotation defaults, and minor documentation clarifications. |

See also: [per-version documentation](../versions/README.md) and the [shared element reference](../elements/README.md).

---
[Back to documentation home](../README.md)
