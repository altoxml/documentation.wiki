# ComposedBlock

*First defined in **ALTO 1.0**.*

## Description

A block that consists of other blocks

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | yes | `ComposedBlockType` | |
| [1.1](../versions/alto-1-1.md) | yes | `ComposedBlockType` | |
| [1.2](../versions/alto-1-2.md) | yes | `ComposedBlockType` | |
| [1.3](../versions/alto-1-3.md) | yes | `ComposedBlockType` | |
| [1.4](../versions/alto-1-4.md) | yes | `ComposedBlockType` | |
| [2.0](../versions/alto-2-0.md) | yes | `ComposedBlockType` | |
| [2.1](../versions/alto-2-1.md) | yes | `ComposedBlockType` | |
| [3.0](../versions/alto-3-0.md) | yes | `ComposedBlockType` | |
| [3.1](../versions/alto-3-1.md) | yes | `ComposedBlockType` | |
| [4.0](../versions/alto-4-0.md) | yes | `ComposedBlockType` | |
| [4.1](../versions/alto-4-1.md) | yes | `ComposedBlockType` | |
| [4.2](../versions/alto-4-2.md) | yes | `ComposedBlockType` | |
| [4.3](../versions/alto-4-3.md) | yes | `ComposedBlockType` | |
| [4.4](../versions/alto-4-4.md) | yes | `ComposedBlockType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` / `BlockTypeID` | required | 1.0+ |  |
| `STYLEREFS` | `xsd:IDREFS` | optional | 1.0+ |  |
| `HEIGHT` | `xsd:int` / `xsd:float` | required / optional | 1.0+ |  |
| `WIDTH` | `xsd:int` / `xsd:float` | required / optional | 1.0+ |  |
| `HPOS` | `xsd:int` / `xsd:float` | required / optional | 1.0+ |  |
| `VPOS` | `xsd:int` / `xsd:float` | required / optional | 1.0+ |  |
| `ROTATION` | `xsd:float` | optional | 1.0+ | Tells the rotation of the block e.g. text or illustration. The value is in degree counterclockwise.<br>Tells the rotation of e.g. text or illustration within the block. The value is in degree counterclockwise. |
| `IDNEXT` | `xsd:IDREF` | optional | 1.1+ | The next block in reading sequence on the page.<br>The next block in reading order of the page (if ReadingOrder is not specified, and elements are not in order). |
| `ZORDER` | `xsd:string` | optional | 1.0 only | The reading sequence of blocks on the page. |
| `TYPE` | `xsd:string` | optional | 1.0+ | A user defined string to identify the type of composed block (e.g. table, advertisement, ...) |
| `FILEID` | `xsd:string` | optional | 1.0+ | A link to an image which contains only the composed block.<br>An ID to link to an image which contains only the composed block. The ID and the file link is defined in the related METS file. |
| `TAGREFS` | `xsd:IDREFS` | optional | 2.1+ |  |
| `CS` | `xsd:boolean` | optional | 2.1+ | Correction Status. Indicates whether manual correction has been done or not. The correction status should be recorded at the highest level possible (Block, TextLine, String). |
| `PROCESSINGREFS` | `xsd:IDREFS` | optional | 4.1+ |  |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [Shape](Shape.md) | 0..1 | 1.0+ |  |
| [TextBlock](TextBlock.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |
| [Illustration](Illustration.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |
| [GraphicalElement](GraphicalElement.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |
| [ComposedBlock](ComposedBlock.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |

## Used in versions

[1.0](../versions/alto-1-0.md), [1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<ComposedBlock>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
