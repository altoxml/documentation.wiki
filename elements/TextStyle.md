# TextStyle

*First defined in **ALTO 1.0**.*

## Description

A text style defines font properties of text.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | yes |  | all font attributes typed `xsd:string`; `FONTSIZE` optional |
| [1.1](../versions/alto-1-1.md) | yes |  | |
| [1.2](../versions/alto-1-2.md) | yes |  | |
| [1.3](../versions/alto-1-3.md) | yes |  | |
| [1.4](../versions/alto-1-4.md) | yes |  | |
| [2.0](../versions/alto-2-0.md) | yes |  | |
| [2.1](../versions/alto-2-1.md) | yes |  | |
| [3.0](../versions/alto-3-0.md) | yes | `TextStyleType` | |
| [3.1](../versions/alto-3-1.md) | yes | `TextStyleType` | |
| [4.0](../versions/alto-4-0.md) | yes | `TextStyleType` | |
| [4.1](../versions/alto-4-1.md) | yes | `TextStyleType` | |
| [4.2](../versions/alto-4-2.md) | yes | `TextStyleType` | |
| [4.3](../versions/alto-4-3.md) | yes | `TextStyleType` | |
| [4.4](../versions/alto-4-4.md) | yes | `TextStyleType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` | optional | 1.0+ |  |
| `FONTFAMILY` | `xsd:string` | optional | 1.0+ | The font name. |
| `FONTTYPE` | `fontTypeType` (`serif`, `sans-serif`) | optional | 1.1+ | Serif or Sans-Serif |
| `FONTWIDTH` | `fontWidthType` (`proportional`, `fixed`) | optional | 1.1+ | fixed or proportional |
| `FONTSIZE` | `xsd:string` / `xsd:float` | required / optional | 1.0+ | The font size, in points (1/72 of an inch). |
| `FONTCOLOR` | `xsd:string` / `xsd:hexBinary` | optional | 1.0+ | Font color as RGB value |
| `FONTSTYLE` | `xsd:string` / `fontStylesType` | optional | 1.0+ | List of any combination of font styles |
| `FONTWEIGHT` | `xsd:string` | optional | 1.0 only |  |
| `FONTPITCH` | `xsd:string` | optional | 1.0 only |  |
| `FONTCHARSET` | `xsd:string` | optional | 1.0 only |  |
| `UNDERLINED` | `xsd:string` | optional | 1.0 only |  |

## Used in versions

[1.0](../versions/alto-1-0.md), [1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<TextStyle>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
