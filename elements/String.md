# String

*First defined in **ALTO 1.4**.*

## Description

A sequence of chars. Strings are separated by white spaces or hyphenation chars.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.4](../versions/alto-1-4.md) | yes | `StringType` | |
| [2.0](../versions/alto-2-0.md) | yes | `StringType` | |
| [2.1](../versions/alto-2-1.md) | yes | `StringType` | |
| [3.0](../versions/alto-3-0.md) | yes | `StringType` | |
| [3.1](../versions/alto-3-1.md) | yes | `StringType` | |
| [4.0](../versions/alto-4-0.md) | yes | `StringType` | |
| [4.1](../versions/alto-4-1.md) | yes | `StringType` | |
| [4.2](../versions/alto-4-2.md) | yes | `StringType` | |
| [4.3](../versions/alto-4-3.md) | yes | `StringType` | |
| [4.4](../versions/alto-4-4.md) | yes | `StringType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` / `StringTypeID` | optional | 1.4+ |  |
| `STYLEREFS` | `xsd:IDREFS` | optional | 1.4+ |  |
| `HEIGHT` | `xsd:float` | optional | 1.4+ |  |
| `WIDTH` | `xsd:float` | optional | 1.4+ |  |
| `HPOS` | `xsd:float` | optional | 1.4+ |  |
| `VPOS` | `xsd:float` | optional | 1.4+ |  |
| `CONTENT` | `xsd:string` / `CONTENTType` | required | 1.4+ |  |
| `STYLE` | `fontStylesType` | optional | 1.4+ | List of any combination of font styles |
| `SUBS_TYPE` | `xsd:string` / `SUBS_TYPEType` (`HypPart1`, `HypPart2`, `Abbreviation`) | optional | 1.4+ | Type of the substitution (if any). |
| `SUBS_CONTENT` | `xsd:string` | optional | 1.4+ | Content of the substiution.<br>Content of the substitution. |
| `WC` | `xsd:float` / `WCType` | optional | 1.4+ | Word Confidence: Confidence level of the ocr for this string. A value between 0 (unsure) and 1 (sure). |
| `CC` | `xsd:string` | optional | 1.4+ | Confidence level of each character in that string. A list of numbers, one number between 0 (sure) and 9 (unsure) for each character. |
| `TAGREFS` | `xsd:IDREFS` | optional | 2.1+ |  |
| `CS` | `xsd:boolean` | optional | 2.1+ | Correction Status. Indicates whether manual correction has been done or not. The correction status should be recorded at the highest level possible (Block, TextLine, String). |
| `LANG` | `xsd:language` | optional | 2.1+ | Attribute to record language of the string. The language should be recorded at the highest level possible. |
| `PROCESSINGREFS` | `xsd:IDREFS` | optional | 4.1+ |  |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [ALTERNATIVE](ALTERNATIVE.md) | 0..unbounded | 1.4+ |  |
| [Shape](Shape.md) | 0..1 | 3.1+ |  |
| [Glyph](Glyph.md) | 0..unbounded | 4.0+ |  |

## Used in versions

[1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<String>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
