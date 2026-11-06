# MeasurementUnit

*First defined in **ALTO 1.1**.*

## Description

All measurement values inside the alto file are related to this unit, except the font size. Coordinates as being used in HPOS and VPOS are absolute coordinates referring to the upper-left corner of a page. The upper left corner of the page is defined as coordinate (0/0). values meaning: mm10: 1/10th of millimeter inch1200: 1/1200th of inch pixel: 1 pixel The values for pixel will be related to the resolution of the image based on which the layout is described. In case the original image is not known the scaling factor can be calculated based on total width and height of the image and the according information of the PAGE element.

> **Note - description evolved across versions.** The annotation text in the schema itself changed over time:
>
> - **1.1**: All measurement values inside the alto file except fontsize are related to this unit. The default is 1/10 of mm
> - **2.1**: All measurement values inside the alto file are related to this unit, except the font size. Coordinates as being used in HPOS and VPOS are absolute coordinates referring to the upper-left corner of a page. The upper left corner of the page is defined as coordinate (0/0). values meaning: mm10: 1/10th of millimeter inch1200: 1/1200th of inch pixel: 1 pixel The values for pixel will be related to the resolution of the image based on which the layout is described. Incase the original image is not known the scaling factor can be calculated based on total width and height of the image and the according information of the PAGE element.
> - **4.4**: All measurement values inside the alto file are related to this unit, except the font size. Coordinates as being used in HPOS and VPOS are absolute coordinates referring to the upper-left corner of a page. The upper left corner of the page is defined as coordinate (0/0). values meaning: mm10: 1/10th of millimeter inch1200: 1/1200th of inch pixel: 1 pixel The values for pixel will be related to the resolution of the image based on which the layout is described. In case the original image is not known the scaling factor can be calculated based on total width and height of the image and the according information of the PAGE element.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | - |  | |
| [1.1](../versions/alto-1-1.md) | yes | `string (enumeration)` | additional value `dpi` (removed in 1.2) |
| [1.2](../versions/alto-1-2.md) | yes | `string (enumeration)` | |
| [1.3](../versions/alto-1-3.md) | yes | `string (enumeration)` | |
| [1.4](../versions/alto-1-4.md) | yes | `string (enumeration)` | |
| [2.0](../versions/alto-2-0.md) | yes | `string (enumeration)` | |
| [2.1](../versions/alto-2-1.md) | yes | `string (enumeration)` | |
| [3.0](../versions/alto-3-0.md) | yes | `MeasurementUnitType` | |
| [3.1](../versions/alto-3-1.md) | yes | `MeasurementUnitType` | |
| [4.0](../versions/alto-4-0.md) | yes | `MeasurementUnitType` | |
| [4.1](../versions/alto-4-1.md) | yes | `MeasurementUnitType` | |
| [4.2](../versions/alto-4-2.md) | yes | `MeasurementUnitType` | |
| [4.3](../versions/alto-4-3.md) | yes | `MeasurementUnitType` | |
| [4.4](../versions/alto-4-4.md) | yes | `MeasurementUnitType` | |

## Used in versions

[1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<MeasurementUnit>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
