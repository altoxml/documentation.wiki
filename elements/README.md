# ALTO Element & Attribute Reference

This is the single source of truth for every element defined anywhere in ALTO 1.0 to 4.4.
Each page documents the element **once**, across all versions, and calls out differences where they exist.
Per-version documents (see [../versions](../versions/README.md)) link back here instead of repeating the definitions.

| Element | First version | Still current (4.4)? | Summary |
|---|---|---|---|
| [ALTERNATIVE](ALTERNATIVE.md) | 1.1 | yes | Any alternative for the word. Alternative can outline a variant of writing by new typing / spelling rules, typically manually done or by ... |
| [alto](alto.md) | 1.0 | yes | ALTO (analyzed layout and text object) stores layout information and OCR recognized text of pages of any kind of printed documents like b... |
| [applicationDescription](applicationDescription.md) | 1.1 | yes | A description of any important characteristics of the application, especially for non-commercial applications. For example, if a non-comm... |
| [BottomMargin](BottomMargin.md) | 1.0 | yes | The area between the bottom line of letterpress or writing and the bottom edge of the leaf. It may contain a page number, a signature num... |
| [Circle](Circle.md) | 1.0 | yes | A circle shape. HPOS and VPOS describe the center of the circle. |
| [ComposedBlock](ComposedBlock.md) | 1.0 | yes | A block that consists of other blocks |
| [Description](Description.md) | 1.1 | yes | Describes general settings of the alto file like measurement units and metadata |
| [documentIdentifier](documentIdentifier.md) | 3.0 | yes | A unique identifier for the document. |
| [ElementRef](ElementRef.md) | 4.3 | yes | A reference to an element such as a block, TextLine, String, or Glyph. |
| [Ellipse](Ellipse.md) | 1.0 | yes | An ellipse shape. HPOS and VPOS describe the center of the ellipse. HLENGTH and VLENGTH are the width and height of the described ellipse. |
| [fileIdentifier](fileIdentifier.md) | 1.1 | yes | A unique identifier for the image file. This is drawn from MIX. |
| [fileName](fileName.md) | 1.1 | yes | The name of the image file from which the OCR text was created (file name, local path or URL). |
| [Glyph](Glyph.md) | 4.0 | yes | Modern OCR software stores information on glyph level. A glyph is essentially a character or ligature. Accordingly the value for the glyp... |
| [GraphicalElement](GraphicalElement.md) | 1.0 | yes | A graphic used to separate blocks. Usually a line or rectangle. |
| [HYP](HYP.md) | 1.0 | yes | A hyphenation char. Can appear only at the end of a line. |
| [Illustration](Illustration.md) | 1.0 | yes | A picture or image. |
| [InnerMargin](InnerMargin.md) | 1.0 | no | That margin of a page adjacent to the binding edge of a book. |
| [Layout](Layout.md) | 1.0 | yes | The root layout element. |
| [LayoutTag](LayoutTag.md) | 2.1 | yes | Tag identifying the type of a region or content from a layout point of view (e.g. table, formula, handwriting, map, stamp, noise). |
| [LeftMargin](LeftMargin.md) | 1.1 | yes | The area between the printspace and the left border of a page. May contain margin notes. |
| [MeasurementUnit](MeasurementUnit.md) | 1.1 | yes | All measurement values inside the alto file are related to this unit, except the font size. Coordinates as being used in HPOS and VPOS ar... |
| [NamedEntityTag](NamedEntityTag.md) | 2.1 | yes | Tag recording a named entity (NER result: person, organisation, location, ...), optionally linked to authorities via URI. |
| [OCRProcessing](OCRProcessing.md) | 1.1 | yes | Element deprecated. 'Processing' should be used instead. |
| [ocrProcessingStep](ocrProcessingStep.md) | 1.1 | yes | Description of the processing step. |
| [OrderedGroup](OrderedGroup.md) | 4.3 | yes | A group containing ordered elements (i.e. the sequence of OrderedGroup, UnorderedGroup or ElementRef subelements is ordered). |
| [OtherTag](OtherTag.md) | 2.1 | yes | Tag for any other kind of information not covered by the other four tag types. |
| [OuterMargin](OuterMargin.md) | 1.0 | no | The space between the text and the outer extremity of the leaf of a book. May contain margin notes. |
| [Page](Page.md) | 1.0 | yes | One page of a book or journal. |
| [ParagraphStyle](ParagraphStyle.md) | 1.0 | yes | A paragraph style defines formatting properties of text blocks. |
| [Polygon](Polygon.md) | 1.0 | yes | A polygon shape. |
| [postProcessingStep](postProcessingStep.md) | 1.1 | yes | Description of the processing step. |
| [preProcessingStep](preProcessingStep.md) | 1.1 | yes | Description of the processing step. |
| [PrintSpace](PrintSpace.md) | 1.0 | yes | Rectangle covering the printed area of a page. Page number and running title are not part of the print space. |
| [Processing](Processing.md) | 4.0 | yes | One processing step applied to create or modify the content (generic replacement of the deprecated OCRProcessing). |
| [processingAgency](processingAgency.md) | 1.1 | yes | Identifies the organizationlevel producer(s) of the processed image. |
| [processingCategory](processingCategory.md) | 4.1 | yes | Classification of the category of operation, how the file was created, including generation, modification, preprocessing, postprocessing ... |
| [processingDateTime](processingDateTime.md) | 1.1 | yes | Date or DateTime the image was processed. |
| [processingSoftware](processingSoftware.md) | 1.1 | yes | Information about a software application. Where applicable, the preferred method for determining this information is by selecting Help --... |
| [processingStepDescription](processingStepDescription.md) | 1.1 | yes | An ordinal listing of the image processing steps performed. For example, "image despeckling." |
| [processingStepSettings](processingStepSettings.md) | 1.1 | yes | A description of any setting of the processing application. For example, for a multi-engine OCR application this might include the engine... |
| [ReadingOrder](ReadingOrder.md) | 4.3 | yes | Describes alternative hierarchical orderings of the page (i.e. total orders over its segments, for linear text flow), in addition to the ... |
| [RightMargin](RightMargin.md) | 1.1 | yes | The area between the printspace and the right border of a page. May contain margin notes. |
| [RoleTag](RoleTag.md) | 2.1 | yes | Tag describing the role of a person involved in creating the content (e.g. author, illustrator, publisher; MARC relators). |
| [Shape](Shape.md) | 1.0 | yes | Describes the bounding shape of a block, if it is not rectangular. |
| [softwareCreator](softwareCreator.md) | 1.1 | yes | The name of the organization or company that created the application. |
| [softwareName](softwareName.md) | 1.1 | yes | The name of the application. |
| [softwareVersion](softwareVersion.md) | 1.1 | yes | The version of the application. |
| [sourceImageInformation](sourceImageInformation.md) | 1.1 | yes | Information to identify the image file from which the OCR text was created. |
| [SP](SP.md) | 1.0 | yes | A white space. |
| [String](String.md) | 1.0 | yes | A sequence of chars. Strings are separated by white spaces or hyphenation chars. |
| [StructureTag](StructureTag.md) | 2.1 | yes | Tag marking structural or functional document elements (e.g. chapter, heading, running title, page number, footnote, TOC). |
| [Styles](Styles.md) | 1.0 | yes | Styles define properties of layout elements. A style defined in a parent element is used as default style for all related children elements. |
| [Tags](Tags.md) | 2.1 | yes | Tag define properties of additional characteristic. The tags are referenced from related content element on Block or String element by at... |
| [TextBlock](TextBlock.md) | 1.0 | yes | A block of text. |
| [TextLine](TextLine.md) | 1.0 | yes | A single line of text. |
| [TextStyle](TextStyle.md) | 1.0 | yes | A text style defines font properties of text. |
| [TopMargin](TopMargin.md) | 1.0 | yes | The area between the top line of print and the upper edge of the leaf. It may contain page number or running title. |
| [UnorderedGroup](UnorderedGroup.md) | 4.3 | yes | A group containing unordered elements (i.e. the sequence of OrderedGroup, UnorderedGroup or ElementRef subelements is arbitrary). |
| [Variant](Variant.md) | 4.0 | yes | Alternative (combined) character for the glyph, outlined by OCR engine or similar recognition processes. In case the variant are two (com... |
| [XmlData](XmlData.md) | 2.1 | yes | The xml data wrapper element XmlData is used to contain XML encoded metadata. The content of an XmlData element can be in any namespace o... |

---
[Back to documentation home](../README.md)
