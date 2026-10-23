# ALTO 1.4

| | |
|---|---|
| Status | Superseded |
| Approximate release date | 2007-08-27 |
| XML namespace | (none - no XML namespace is declared in this version) |
| Canonical schema URL | [https://www.loc.gov/standards/alto/v1/alto-1-4.xsd](https://www.loc.gov/standards/alto/v1/alto-1-4.xsd) |
| Next version | [2.0](alto-2-0.md) - see [changes 1.4 -> 2.0](../changes/1-4-to-2-0.md) |

## Summary

Last version maintained before stewardship of ALTO moved to the Library of Congress. No XML namespace is declared; the root `alto` element is unqualified.

## What changed to get here

- add "Description" element
- change "InnerMargin/OuterMargin" to "LeftMargin/RightMargin"; add POSITION attribute to PAGE
- add PROCESSING attribute to PAGE
- internal changes to validate with the Xerces parser
- define font styles by enumeration
- change WC (word confidence) attribute to xsd:float in the range 0 to 1
- add ALTERNATIVE as a child of STRING
- add language attribute to Textblock and STRING
- fix problem with multiple use of blockgroup; add measurement enumeration 'inch1200'
- FILEID attribute of ComposedBlock changed from xsd:IDREF to xsd:string
- ZORDER attribute of BlockType renamed to IDNEXT
- ACCURACY attribute added to PAGE (OCR accuracy)
- CS attribute added to TEXTLINE (manual correction status)
- adapt xlink namespace/schema location to avoid conflicts with METS (version 1.3)
- add QUALITY_DETAIL attribute to PAGE
- add "Cover" value to the POSITION attribute of PAGE
- specify interpretation of confidence values (CC, WC, PC, ACCURACY)

This is the earliest version covered by this documentation set; see the full [version change history](../changes/README.md) for later transitions.

## Document structure

Element tree starting at the document root (`<alto>`). Every element name links to its shared definition in the [element reference](../elements/README.md); cardinalities shown in parentheses where not exactly 1.

- [alto](../elements/alto.md)
  - [Description](../elements/Description.md)
    - [MeasurementUnit](../elements/MeasurementUnit.md)
    - [sourceImageInformation](../elements/sourceImageInformation.md)
      - [fileName](../elements/fileName.md)
      - [fileIdentifier](../elements/fileIdentifier.md)
    - [OCRProcessing](../elements/OCRProcessing.md)
      - [preProcessingStep](../elements/preProcessingStep.md)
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
        - [processingDateTime](../elements/processingDateTime.md) (see element page for full content - omitted here to avoid repetition)
        - [processingAgency](../elements/processingAgency.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepDescription](../elements/processingStepDescription.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepSettings](../elements/processingStepSettings.md) (see element page for full content - omitted here to avoid repetition)
        - [processingSoftware](../elements/processingSoftware.md) (see element page for full content - omitted here to avoid repetition)
      - [postProcessingStep](../elements/postProcessingStep.md)
        - [processingDateTime](../elements/processingDateTime.md) (see element page for full content - omitted here to avoid repetition)
        - [processingAgency](../elements/processingAgency.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepDescription](../elements/processingStepDescription.md) (see element page for full content - omitted here to avoid repetition)
        - [processingStepSettings](../elements/processingStepSettings.md) (see element page for full content - omitted here to avoid repetition)
        - [processingSoftware](../elements/processingSoftware.md) (see element page for full content - omitted here to avoid repetition)
  - [Styles](../elements/Styles.md)
    - [TextStyle](../elements/TextStyle.md)
    - [ParagraphStyle](../elements/ParagraphStyle.md)
  - [Layout](../elements/Layout.md)
    - [Page](../elements/Page.md)
      - [TopMargin](../elements/TopMargin.md)
        - [TextBlock](../elements/TextBlock.md)
          - [Shape](../elements/Shape.md)
            - [Polygon](../elements/Polygon.md)
            - [Ellipse](../elements/Ellipse.md)
            - [Circle](../elements/Circle.md)
          - [TextLine](../elements/TextLine.md)
            - [String](../elements/String.md)
              - [ALTERNATIVE](../elements/ALTERNATIVE.md)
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
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [RightMargin](../elements/RightMargin.md)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [BottomMargin](../elements/BottomMargin.md)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [PrintSpace](../elements/PrintSpace.md)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)

_(Each element is expanded only at its first occurrence in the tree; repeated appearances link to the element page instead of repeating its full subtree.)_

## Elements defined in ALTO 1.4

| Element | Shared definition |
|---|---|
| ALTERNATIVE | [reference](../elements/ALTERNATIVE.md) |
| alto | [reference](../elements/alto.md) |
| applicationDescription | [reference](../elements/applicationDescription.md) |
| BottomMargin | [reference](../elements/BottomMargin.md) |
| Circle | [reference](../elements/Circle.md) |
| ComposedBlock | [reference](../elements/ComposedBlock.md) |
| Description | [reference](../elements/Description.md) |
| Ellipse | [reference](../elements/Ellipse.md) |
| fileIdentifier | [reference](../elements/fileIdentifier.md) |
| fileName | [reference](../elements/fileName.md) |
| GraphicalElement | [reference](../elements/GraphicalElement.md) |
| HYP | [reference](../elements/HYP.md) |
| Illustration | [reference](../elements/Illustration.md) |
| Layout | [reference](../elements/Layout.md) |
| LeftMargin | [reference](../elements/LeftMargin.md) |
| MeasurementUnit | [reference](../elements/MeasurementUnit.md) |
| OCRProcessing | [reference](../elements/OCRProcessing.md) |
| ocrProcessingStep | [reference](../elements/ocrProcessingStep.md) |
| Page | [reference](../elements/Page.md) |
| ParagraphStyle | [reference](../elements/ParagraphStyle.md) |
| Polygon | [reference](../elements/Polygon.md) |
| postProcessingStep | [reference](../elements/postProcessingStep.md) |
| preProcessingStep | [reference](../elements/preProcessingStep.md) |
| PrintSpace | [reference](../elements/PrintSpace.md) |
| processingAgency | [reference](../elements/processingAgency.md) |
| processingDateTime | [reference](../elements/processingDateTime.md) |
| processingSoftware | [reference](../elements/processingSoftware.md) |
| processingStepDescription | [reference](../elements/processingStepDescription.md) |
| processingStepSettings | [reference](../elements/processingStepSettings.md) |
| RightMargin | [reference](../elements/RightMargin.md) |
| Shape | [reference](../elements/Shape.md) |
| softwareCreator | [reference](../elements/softwareCreator.md) |
| softwareName | [reference](../elements/softwareName.md) |
| softwareVersion | [reference](../elements/softwareVersion.md) |
| sourceImageInformation | [reference](../elements/sourceImageInformation.md) |
| SP | [reference](../elements/SP.md) |
| String | [reference](../elements/String.md) |
| Styles | [reference](../elements/Styles.md) |
| TextBlock | [reference](../elements/TextBlock.md) |
| TextLine | [reference](../elements/TextLine.md) |
| TextStyle | [reference](../elements/TextStyle.md) |
| TopMargin | [reference](../elements/TopMargin.md) |

## Samples

> **[Sample placeholder]** End-to-end sample ALTO 1.4 documents will be added here/linked once the board agrees the sample format (see [samples/README.md](../samples/README.md)).

---
All versions: [1.4](alto-1-4.md) | [2.0](alto-2-0.md) | [2.1](alto-2-1.md) | [3.0](alto-3-0.md) | [3.1](alto-3-1.md) | [4.0](alto-4-0.md) | [4.1](alto-4-1.md) | [4.2](alto-4-2.md) | [4.3](alto-4-3.md) | [4.4](alto-4-4.md)

[Back to documentation home](../README.md) | [Element reference](../elements/README.md) | [Change history](../changes/README.md)
