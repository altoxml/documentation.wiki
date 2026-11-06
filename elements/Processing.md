# Processing

*First defined in **ALTO 4.0**.*

## Description

Describes one processing step applied to create or modify the content of the ALTO file (date, agency, description, settings and software used). It was introduced in ALTO 4.0 as the generic replacement of the deprecated [OCRProcessing](OCRProcessing.md) element and its fixed pre-, OCR and post-processing steps; the element may be repeated, one per step. The required `ID` allows a step to be referenced, for example from the `PROCESSING` attribute of [Page](Page.md). Since ALTO 4.1 the kind of step can be classified with [processingCategory](processingCategory.md) (`contentGeneration`, `contentModification`, `preOperation`, `postOperation`, `other`).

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
| [4.0](../versions/alto-4-0.md) | yes | `processingStepType` | |
| [4.1](../versions/alto-4-1.md) | yes | `processingStepType` | |
| [4.2](../versions/alto-4-2.md) | yes | `processingStepType` | |
| [4.3](../versions/alto-4-3.md) | yes | `processingStepType` | |
| [4.4](../versions/alto-4-4.md) | yes | `processingStepType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` | required | 4.0+ |  |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [processingDateTime](processingDateTime.md) | 0..1 | 4.0+ |  |
| [processingAgency](processingAgency.md) | 0..1 | 4.0+ |  |
| [processingStepDescription](processingStepDescription.md) | 0..unbounded | 4.0+ |  |
| [processingStepSettings](processingStepSettings.md) | 0..1 | 4.0+ |  |
| [processingSoftware](processingSoftware.md) | 0..1 | 4.0+ |  |
| [processingCategory](processingCategory.md) | 0..1 | 4.1+ |  |

## Used in versions

[4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<Processing>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
