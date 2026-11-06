# OrderedGroup

*First defined in **ALTO 4.3**.*

## Description

A group containing ordered elements (i.e. the sequence of OrderedGroup, UnorderedGroup or ElementRef subelements is ordered).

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
| [4.0](../versions/alto-4-0.md) | - |  | |
| [4.1](../versions/alto-4-1.md) | - |  | |
| [4.2](../versions/alto-4-2.md) | - |  | |
| [4.3](../versions/alto-4-3.md) | yes | `OrderedGroupType` | |
| [4.4](../versions/alto-4-4.md) | yes | `OrderedGroupType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` | required | 4.3+ |  |
| `TAGREFS` | `xsd:IDREFS` | optional | 4.3+ | Optionally annotates the role of the group in the reading order with one or more tags. Examples could be distinguishing parallel texts or apparatus criticus and main text. |
| `REF` | `xsd:IDREFS` | optional | 4.3+ | A link to the referenced element. Valid target elements are any block type, TextLine, or String. |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [ElementRef](ElementRef.md) | 1..unbounded | 4.3+ |  |
| [OrderedGroup](OrderedGroup.md) | 1..unbounded | 4.3+ |  |
| [UnorderedGroup](UnorderedGroup.md) | 1..unbounded | 4.3+ |  |

## Used in versions

[4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<OrderedGroup>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
