# Page

*First defined in **ALTO 1.0**.*

## Description

One page of a book or journal.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | yes |  | `QUALITY` limited to `Missing`, `Damaged`, `OK` |
| [1.1](../versions/alto-1-1.md) | yes |  | `QUALITY` limited to `Missing`, `Damaged`, `OK`; `POSITION` without `Cover` |
| [1.2](../versions/alto-1-2.md) | yes |  | `QUALITY` accepts both `As in Original` and `As in original`; `POSITION` without `Cover` |
| [1.3](../versions/alto-1-3.md) | yes |  | `QUALITY` accepts only the spelling `As in Original`; `POSITION` without `Cover` |
| [1.4](../versions/alto-1-4.md) | yes |  | |
| [2.0](../versions/alto-2-0.md) | yes |  | |
| [2.1](../versions/alto-2-1.md) | yes |  | |
| [3.0](../versions/alto-3-0.md) | yes | `PageType` | |
| [3.1](../versions/alto-3-1.md) | yes | `PageType` | |
| [4.0](../versions/alto-4-0.md) | yes | `PageType` | |
| [4.1](../versions/alto-4-1.md) | yes | `PageType` | |
| [4.2](../versions/alto-4-2.md) | yes | `PageType` | |
| [4.3](../versions/alto-4-3.md) | yes | `PageType` | |
| [4.4](../versions/alto-4-4.md) | yes | `PageType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` / `PageID` | required | 1.0+ |  |
| `PAGECLASS` | `xsd:string` | optional | 1.0+ | Any user-defined class like title page. |
| `STYLEREFS` | `xsd:IDREFS` | optional | 1.0+ |  |
| `HEIGHT` | `xsd:int` / `xsd:float` | optional | 1.0+ |  |
| `WIDTH` | `xsd:int` / `xsd:float` | optional | 1.0+ |  |
| `PHYSICAL_IMG_NR` | `xsd:int` / `xsd:float` | required | 1.0+ | The number of the page within the document. |
| `PRINTED_IMG_NR` | `xsd:string` | optional | 1.0+ | The page number that is printed on the page. |
| `QUALITY` | `xsd:string` / `QualityType` (`OK`, `Missing`, `Missing in original`, `Damaged`, `Retained`, `Target`, `As in original`) | optional | 1.0+ | Gives brief information about original page quality |
| `QUALITY_DETAIL` | `xsd:string` / `QualityDetailType` | optional | 1.4+ | Gives more details about the original page quality, since QUALITY attribute gives only brief and restrictive information |
| `POSITION` | `xsd:string` / `PositionType` (`Left`, `Right`, `Foldout`, `Single`, `Cover`) | optional | 1.1+ | Position of the page. Could be lefthanded, righthanded, foldout or single if it has no special position.<br>Position of the page. Could be lefthanded, righthanded, cover, foldout or single if it has no special position. |
| `PROCESSING` | `xsd:IDREF` | optional | 1.1+ | A link to the processing description that has been used for this page. |
| `ACCURACY` | `xsd:float` | optional | 1.2+ | Estimated percentage of OCR Accuracy<br>Estimated percentage of OCR Accuracy in range from 0 to 100 |
| `PC` | `xsd:float` / `PCType` | optional | 1.2+ | Page Confidence: Confidence level of the ocr for this page. A value between 0 and 1.<br>Page Confidence: Confidence level of the ocr for this page. A value between 0 (unsure) and 1 (sure). |
| `PROCESSINGREFS` | `xsd:IDREFS` | optional | 4.1+ |  |
| `ROTATION` | `xsd:float` | optional | 4 | Default rotation for text or illustrations on this page. The value is in degree counterclockwise. The default value can be overwritten on lower levels (Textblock, Textline, etc) |
| `LANG` | `xsd:language` | optional | 4 | Default language for text on this page. The default value can be overwritten on lower levels (Textblock, Textline, etc) |
| `OTHERLANGS` | `ListOfLanguages` | optional | 4 | Other languages that appear on this page. Provides a convenient way to summarize all the languages found on a particular page, without parsing the entire file |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [TopMargin](TopMargin.md) | 0..1 | 1.0+ |  |
| [InnerMargin](InnerMargin.md) | 0..1 | 1.0 only |  |
| [OuterMargin](OuterMargin.md) | 0..1 | 1.0 only |  |
| [LeftMargin](LeftMargin.md) | 0..1 | 1.1+ |  |
| [RightMargin](RightMargin.md) | 0..1 | 1.1+ |  |
| [BottomMargin](BottomMargin.md) | 0..1 | 1.0+ |  |
| [PrintSpace](PrintSpace.md) | 0..1 | 1.0+ |  |

## Used in versions

[1.0](../versions/alto-1-0.md), [1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<Page>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
