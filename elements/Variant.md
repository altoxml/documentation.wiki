# Variant

*First defined in **ALTO 4.0**.*

## Description

Alternative (combined) character for the glyph, outlined by OCR engine or similar recognition processes. In case the variant are two (combining) characters, two characters are outlined in one Variant element. E.g. a Glyph element with CONTENT="m" can have a Variant element with the content "rn". Details for different use-cases see on the samples on GitHub.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | - |  | |
| [1.1](../versions/alto-1-1.md) | - |  | |
| [1.2](../versions/alto-1-2.md) | - |  | |
| [1.3](../versions/alto-1-3.md) | - |  | |
| [1.4](../versions/alto-1-4.md) | - |  | |
| [2.0](../versions/alto-2-0.md) | - |  | |
| [2.1](../versions/alto-2-1.md) | - |  | |
| [3.0](../versions/alto-3-0.md) | - |  | |
| [3.1](../versions/alto-3-1.md) | - |  | |
| [4.0](../versions/alto-4-0.md) | yes | `VariantType` | |
| [4.1](../versions/alto-4-1.md) | yes | `VariantType` | |
| [4.2](../versions/alto-4-2.md) | yes | `VariantType` | |
| [4.3](../versions/alto-4-3.md) | yes | `VariantType` | |
| [4.4](../versions/alto-4-4.md) | yes | `VariantType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `CONTENT` | `xsd:string` | optional | 4.0+ | Each Variant represents an option for the glyph that the OCR software detected as possible alternatives. In case the variant are two (combining) characters, two characters are outlined in one Variant element. E.g. a Glyph element with CONTENT="m" can have a Variant element with the content "rn". Details for different use-cases see on the samples on GitHub. |
| `VC` | `xsd:float` | optional | 4.0+ | This VC attribute records a float value between 0.0 and 1.0 that expresses the level of confidence for the variant where is 1 is certain. This attribute is optional. If it is not available, the default value for the variant is “0”. The VC attribute semantic is the same as the GC attribute on the Glyph element. |

## Used in versions

[4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<Variant>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
