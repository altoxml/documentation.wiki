# Glyph

*First defined in **ALTO 4.0**.*

## Description

Modern OCR software stores information on glyph level. A glyph is essentially a character or ligature. Accordingly the value for the glyph element will be defined as follows: Pre-composed representation = base + combining character(s) (decomposed representation) See http://www.fileformat.info/info/unicode/char/0101/index.htm "U+0101" = (U+0061) + (U+0304) "combining characters" ("base characters" in combination with non-spacing marks or characters which are combined to one) are represented as one "glyph", e.g. áàâ. Each glyph has its own coordinate information and must be separately addressable as a distinct object. Correction and verification processes can be carried out for individual characters. Post-OCR analysis of the text as well as adaptive OCR algorithm must be able to record information on glyph level. In order to reproduce the decision of the OCR software, optional characters must be recorded. These are called variants. The OCR software evaluates each variant and picks the one with the highest confidence score as the glyph. The confidence score expresses how confident the OCR software is that a single glyph had been recognized correctly. The glyph elements are in order of the word. Each glyph need to be recorded to built up the whole word sequence. The glyph’s CONTENT attribute is no replacement for the string’s CONTENT attribute. Due to post-processing steps such as correction the values of both attributes may be inconsistent.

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
| [4.0](../versions/alto-4-0.md) | yes | `GlyphType` | |
| [4.1](../versions/alto-4-1.md) | yes | `GlyphType` | |
| [4.2](../versions/alto-4-2.md) | yes | `GlyphType` | |
| [4.3](../versions/alto-4-3.md) | yes | `GlyphType` | |
| [4.4](../versions/alto-4-4.md) | yes | `GlyphType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` | optional | 4.0+ |  |
| `CONTENT` | `xsd:string` | required | 4.0+ | CONTENT contains the precomposed representation (combining character) of the character from the parent String element. The sequence position of the Gylph element matches the position of the character in the String.<br>CONTENT contains the precomposed representation (combining character) of the character from the parent String element. The sequence position of the Glyph element matches the position of the character in the String. |
| `GC` | `xsd:float` | optional | 4.0+ | This GC attribute records a float value between 0.0 and 1.0 that expresses the level of confidence for the variant where is 1 is certain. This attribute is optional. If it is not available, the default value for the variant is “0”. The GC attribute semantic is the same as the WC attribute on the String element and VC on Variant element.<br>This GC attribute records a float value between 0.0 and 1.0 that expresses the level of confidence for the glyph where 1 is certain. This attribute is optional. If it is not available, the default value for the glyph is “0”. The GC attribute semantic is the same as the WC attribute on the String element and VC on Variant element. |
| `HEIGHT` | `xsd:float` | optional | 4.0+ |  |
| `WIDTH` | `xsd:float` | optional | 4.0+ |  |
| `HPOS` | `xsd:float` | optional | 4.0+ |  |
| `VPOS` | `xsd:float` | optional | 4.0+ |  |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [Shape](Shape.md) | 0..1 | 4.0+ |  |
| [Variant](Variant.md) | 0..unbounded | 4.0+ |  |

## Used in versions

[4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<Glyph>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
