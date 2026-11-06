# ALTO 4.3

| | |
|---|---|
| Status | Superseded |
| Approximate release date | 2022-05-01 |
| XML namespace | `http://www.loc.gov/standards/alto/ns-v4#` |
| Canonical schema URL | [https://www.loc.gov/standards/alto/v4/alto-4-3.xsd](https://www.loc.gov/standards/alto/v4/alto-4-3.xsd) |
| Previous version | [4.2](alto-4-2.md) - see [changes 4.2 -> 4.3](../changes/4-2-to-4-3.md) |
| Next version | [4.4](alto-4-4.md) - see [changes 4.3 -> 4.4](../changes/4-3-to-4-4.md) |

## Summary

Adds explicit, inline-direction-aware reading order (ReadingOrder/OrderedGroup/UnorderedGroup/ElementRef) alongside the legacy IDNEXT mechanism, and bidirectional text support (BASEDIRECTION).

## What changed to get here

- added BASEDIRECTION attribute (base direction / line orientation) to TextLine and BlockType
- added support for explicit reading-order definitions with the ReadingOrder element, containing UnorderedGroup(s), OrderedGroup(s) and ElementRef(s)

Full structured diff from the previous version: [changes/4-2-to-4-3.md](../changes/4-2-to-4-3.md).

## Document structure

Element tree starting at the document root (`<alto>`). Every element name links to its shared definition in the [element reference](../elements/README.md); cardinalities shown in parentheses where not exactly 1.

- [alto](../elements/alto.md)
  - [Description](../elements/Description.md)
    - [MeasurementUnit](../elements/MeasurementUnit.md)
    - [sourceImageInformation](../elements/sourceImageInformation.md)
      - [fileName](../elements/fileName.md)
      - [fileIdentifier](../elements/fileIdentifier.md)
      - [documentIdentifier](../elements/documentIdentifier.md)
    - [OCRProcessing](../elements/OCRProcessing.md)
      - [preProcessingStep](../elements/preProcessingStep.md)
        - [processingCategory](../elements/processingCategory.md)
        - [processingDateTime](../elements/processingDateTime.md)
        - [processingAgency](../elements/processingAgency.md)
        - [processingStepDescription](../elements/processingStepDescription.md)
        - [processingStepSettings](../elements/processingStepSettings.md)
        - [processingSoftware](../elements/processingSoftware.md)
          - [softwareCreator](../elements/softwareCreator.md)
          - [softwareName](../elements/softwareName.md)
          - [softwareVersion](../elements/softwareVersion.md)
          - [applicationDescription](../elements/applicationDescription.md)
      - [ocrProcessingStep](../elements/ocrProcessingStep.md)
        - [processingCategory](../elements/processingCategory.md) (see element page for full content - omitted here to avoid repetition)
        - [processingDateTime](../elements/processingDateTime.md) (see element page for full content - omitted here to avoid repetition)
        - [processingAgency](../elements/processingAgency.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepDescription](../elements/processingStepDescription.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepSettings](../elements/processingStepSettings.md) (see element page for full content - omitted here to avoid repetition)
        - [processingSoftware](../elements/processingSoftware.md) (see element page for full content - omitted here to avoid repetition)
      - [postProcessingStep](../elements/postProcessingStep.md)
        - [processingCategory](../elements/processingCategory.md) (see element page for full content - omitted here to avoid repetition)
        - [processingDateTime](../elements/processingDateTime.md) (see element page for full content - omitted here to avoid repetition)
        - [processingAgency](../elements/processingAgency.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepDescription](../elements/processingStepDescription.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepSettings](../elements/processingStepSettings.md) (see element page for full content - omitted here to avoid repetition)
        - [processingSoftware](../elements/processingSoftware.md) (see element page for full content - omitted here to avoid repetition)
    - [Processing](../elements/Processing.md)
      - [processingCategory](../elements/processingCategory.md) (see element page for full content - omitted here to avoid repetition)
      - [processingDateTime](../elements/processingDateTime.md) (see element page for full content - omitted here to avoid repetition)
      - [processingAgency](../elements/processingAgency.md) (see element page for full content - omitted here to avoid repetition)
      - [processingStepDescription](../elements/processingStepDescription.md) (see element page for full content - omitted here to avoid repetition)
      - [processingStepSettings](../elements/processingStepSettings.md) (see element page for full content - omitted here to avoid repetition)
      - [processingSoftware](../elements/processingSoftware.md) (see element page for full content - omitted here to avoid repetition)
  - [Styles](../elements/Styles.md)
    - [TextStyle](../elements/TextStyle.md)
    - [ParagraphStyle](../elements/ParagraphStyle.md)
  - [Tags](../elements/Tags.md)
    - [LayoutTag](../elements/LayoutTag.md)
      - [XmlData](../elements/XmlData.md)
    - [StructureTag](../elements/StructureTag.md)
      - [XmlData](../elements/XmlData.md) (see element page for full content - omitted here to avoid repetition)
    - [RoleTag](../elements/RoleTag.md)
      - [XmlData](../elements/XmlData.md) (see element page for full content - omitted here to avoid repetition)
    - [NamedEntityTag](../elements/NamedEntityTag.md)
      - [XmlData](../elements/XmlData.md) (see element page for full content - omitted here to avoid repetition)
    - [OtherTag](../elements/OtherTag.md)
      - [XmlData](../elements/XmlData.md) (see element page for full content - omitted here to avoid repetition)
  - [ReadingOrder](../elements/ReadingOrder.md)
    - [OrderedGroup](../elements/OrderedGroup.md)
      - [ElementRef](../elements/ElementRef.md)
      - [OrderedGroup](../elements/OrderedGroup.md) (see element page for full content - omitted here to avoid repetition)
      - [UnorderedGroup](../elements/UnorderedGroup.md)
        - [ElementRef](../elements/ElementRef.md) (see element page for full content - omitted here to avoid repetition)
        - [OrderedGroup](../elements/OrderedGroup.md) (see element page for full content - omitted here to avoid repetition)
        - [UnorderedGroup](../elements/UnorderedGroup.md) (see element page for full content - omitted here to avoid repetition)
    - [UnorderedGroup](../elements/UnorderedGroup.md) (see element page for full content - omitted here to avoid repetition)
  - [Layout](../elements/Layout.md)
    - [Page](../elements/Page.md)
      - [TopMargin](../elements/TopMargin.md)
        - [Shape](../elements/Shape.md)
          - [Polygon](../elements/Polygon.md)
          - [Ellipse](../elements/Ellipse.md)
          - [Circle](../elements/Circle.md)
        - [TextBlock](../elements/TextBlock.md)
          - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
          - [TextLine](../elements/TextLine.md)
            - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
            - [String](../elements/String.md)
              - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
              - [ALTERNATIVE](../elements/ALTERNATIVE.md)
              - [Glyph](../elements/Glyph.md)
                - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
                - [Variant](../elements/Variant.md)
            - [SP](../elements/SP.md)
            - [HYP](../elements/HYP.md)
        - [Illustration](../elements/Illustration.md)
          - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md)
          - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md)
          - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
          - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
          - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
          - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
          - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [LeftMargin](../elements/LeftMargin.md)
        - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [RightMargin](../elements/RightMargin.md)
        - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [BottomMargin](../elements/BottomMargin.md)
        - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [PrintSpace](../elements/PrintSpace.md)
        - [Shape](../elements/Shape.md) (see element page for full content - omitted here to avoid repetition)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)

_(Each element is expanded only at its first occurrence in the tree; repeated appearances link to the element page instead of repeating its full subtree.)_

## Elements defined in ALTO 4.3

| Element | Shared definition |
|---|---|
| ALTERNATIVE | [reference](../elements/ALTERNATIVE.md) |
| alto | [reference](../elements/alto.md) |
| applicationDescription | [reference](../elements/applicationDescription.md) |
| BottomMargin | [reference](../elements/BottomMargin.md) |
| Circle | [reference](../elements/Circle.md) |
| ComposedBlock | [reference](../elements/ComposedBlock.md) |
| Description | [reference](../elements/Description.md) |
| documentIdentifier | [reference](../elements/documentIdentifier.md) |
| ElementRef | [reference](../elements/ElementRef.md) |
| Ellipse | [reference](../elements/Ellipse.md) |
| fileIdentifier | [reference](../elements/fileIdentifier.md) |
| fileName | [reference](../elements/fileName.md) |
| Glyph | [reference](../elements/Glyph.md) |
| GraphicalElement | [reference](../elements/GraphicalElement.md) |
| HYP | [reference](../elements/HYP.md) |
| Illustration | [reference](../elements/Illustration.md) |
| Layout | [reference](../elements/Layout.md) |
| LayoutTag | [reference](../elements/LayoutTag.md) |
| LeftMargin | [reference](../elements/LeftMargin.md) |
| MeasurementUnit | [reference](../elements/MeasurementUnit.md) |
| NamedEntityTag | [reference](../elements/NamedEntityTag.md) |
| OCRProcessing | [reference](../elements/OCRProcessing.md) |
| ocrProcessingStep | [reference](../elements/ocrProcessingStep.md) |
| OrderedGroup | [reference](../elements/OrderedGroup.md) |
| OtherTag | [reference](../elements/OtherTag.md) |
| Page | [reference](../elements/Page.md) |
| ParagraphStyle | [reference](../elements/ParagraphStyle.md) |
| Polygon | [reference](../elements/Polygon.md) |
| postProcessingStep | [reference](../elements/postProcessingStep.md) |
| preProcessingStep | [reference](../elements/preProcessingStep.md) |
| PrintSpace | [reference](../elements/PrintSpace.md) |
| Processing | [reference](../elements/Processing.md) |
| processingAgency | [reference](../elements/processingAgency.md) |
| processingCategory | [reference](../elements/processingCategory.md) |
| processingDateTime | [reference](../elements/processingDateTime.md) |
| processingSoftware | [reference](../elements/processingSoftware.md) |
| processingStepDescription | [reference](../elements/processingStepDescription.md) |
| processingStepSettings | [reference](../elements/processingStepSettings.md) |
| ReadingOrder | [reference](../elements/ReadingOrder.md) |
| RightMargin | [reference](../elements/RightMargin.md) |
| RoleTag | [reference](../elements/RoleTag.md) |
| Shape | [reference](../elements/Shape.md) |
| softwareCreator | [reference](../elements/softwareCreator.md) |
| softwareName | [reference](../elements/softwareName.md) |
| softwareVersion | [reference](../elements/softwareVersion.md) |
| sourceImageInformation | [reference](../elements/sourceImageInformation.md) |
| SP | [reference](../elements/SP.md) |
| String | [reference](../elements/String.md) |
| StructureTag | [reference](../elements/StructureTag.md) |
| Styles | [reference](../elements/Styles.md) |
| Tags | [reference](../elements/Tags.md) |
| TextBlock | [reference](../elements/TextBlock.md) |
| TextLine | [reference](../elements/TextLine.md) |
| TextStyle | [reference](../elements/TextStyle.md) |
| TopMargin | [reference](../elements/TopMargin.md) |
| UnorderedGroup | [reference](../elements/UnorderedGroup.md) |
| Variant | [reference](../elements/Variant.md) |
| XmlData | [reference](../elements/XmlData.md) |

## Samples

> **[Sample placeholder]** End-to-end sample ALTO 4.3 documents will be added here/linked once the board agrees the sample format (see [samples/README.md](../samples/README.md)).

---
All versions: [1.0](alto-1-0.md) | [1.1](alto-1-1.md) | [1.2](alto-1-2.md) | [1.3](alto-1-3.md) | [1.4](alto-1-4.md) | [2.0](alto-2-0.md) | [2.1](alto-2-1.md) | [3.0](alto-3-0.md) | [3.1](alto-3-1.md) | [4.0](alto-4-0.md) | [4.1](alto-4-1.md) | [4.2](alto-4-2.md) | [4.3](alto-4-3.md) | [4.4](alto-4-4.md)

[Back to documentation home](../README.md) | [Element reference](../elements/README.md) | [Change history](../changes/README.md)
