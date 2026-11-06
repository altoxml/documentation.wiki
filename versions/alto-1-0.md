# ALTO 1.0

| | |
|---|---|
| Status | Superseded |
| Approximate release date | 2004-12-10 |
| XML namespace | (none - no XML namespace is declared in this version) |
| Canonical schema URL | [https://www.loc.gov/standards/alto/v1/alto-1-0.xsd](https://www.loc.gov/standards/alto/v1/alto-1-0.xsd) |
| Next version | [1.1](alto-1-1.md) - see [changes 1.0 -> 1.1](../changes/1-0-to-1-1.md) |

## Summary

Original ALTO version prepared by CCS GmbH for docWORKS/METAe, with the assistance of the University of Innsbruck and the University of Graz (schema version string `1.0-03`). No XML namespace is declared; the root `alto` element is unqualified. XLink attributes use the namespace `http://www.w3.org/TR/xlink`, imported from a CCS-hosted schema (`http://schema.ccs-gmbh.com/METAe/xlink.xsd`). This version has no Description (metadata) section, uses InnerMargin/OuterMargin instead of LeftMargin/RightMargin, and declares many attributes without a data type.

## What changed to get here

Initial version; the schema carries no change history.

This is the earliest version covered by this documentation set; see the full [version change history](../changes/README.md) for later transitions.

## Document structure

Element tree starting at the document root (`<alto>`). Every element name links to its shared definition in the [element reference](../elements/README.md); cardinalities shown in parentheses where not exactly 1.

- [alto](../elements/alto.md)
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
      - [InnerMargin](../elements/InnerMargin.md)
        - [TextBlock](../elements/TextBlock.md) (see element page for full content - omitted here to avoid repetition)
        - [Illustration](../elements/Illustration.md) (see element page for full content - omitted here to avoid repetition)
        - [GraphicalElement](../elements/GraphicalElement.md) (see element page for full content - omitted here to avoid repetition)
        - [ComposedBlock](../elements/ComposedBlock.md) (see element page for full content - omitted here to avoid repetition)
      - [OuterMargin](../elements/OuterMargin.md)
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

## Elements defined in ALTO 1.0

| Element | Shared definition |
|---|---|
| alto | [reference](../elements/alto.md) |
| BottomMargin | [reference](../elements/BottomMargin.md) |
| Circle | [reference](../elements/Circle.md) |
| ComposedBlock | [reference](../elements/ComposedBlock.md) |
| Ellipse | [reference](../elements/Ellipse.md) |
| GraphicalElement | [reference](../elements/GraphicalElement.md) |
| HYP | [reference](../elements/HYP.md) |
| Illustration | [reference](../elements/Illustration.md) |
| InnerMargin | [reference](../elements/InnerMargin.md) |
| Layout | [reference](../elements/Layout.md) |
| OuterMargin | [reference](../elements/OuterMargin.md) |
| Page | [reference](../elements/Page.md) |
| ParagraphStyle | [reference](../elements/ParagraphStyle.md) |
| Polygon | [reference](../elements/Polygon.md) |
| PrintSpace | [reference](../elements/PrintSpace.md) |
| Shape | [reference](../elements/Shape.md) |
| SP | [reference](../elements/SP.md) |
| String | [reference](../elements/String.md) |
| Styles | [reference](../elements/Styles.md) |
| TextBlock | [reference](../elements/TextBlock.md) |
| TextLine | [reference](../elements/TextLine.md) |
| TextStyle | [reference](../elements/TextStyle.md) |
| TopMargin | [reference](../elements/TopMargin.md) |

## Samples

> **[Sample placeholder]** End-to-end sample ALTO 1.0 documents will be added here/linked once the board agrees the sample format (see [samples/README.md](../samples/README.md)).

---
All versions: [1.0](alto-1-0.md) | [1.1](alto-1-1.md) | [1.2](alto-1-2.md) | [1.3](alto-1-3.md) | [1.4](alto-1-4.md) | [2.0](alto-2-0.md) | [2.1](alto-2-1.md) | [3.0](alto-3-0.md) | [3.1](alto-3-1.md) | [4.0](alto-4-0.md) | [4.1](alto-4-1.md) | [4.2](alto-4-2.md) | [4.3](alto-4-3.md) | [4.4](alto-4-4.md)

[Back to documentation home](../README.md) | [Element reference](../elements/README.md) | [Change history](../changes/README.md)
