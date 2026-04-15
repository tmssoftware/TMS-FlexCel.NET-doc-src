---
uid: TDrawingCoordinate
description: TDrawingCoordinate
---

# TDrawingCoordinate Structure

A coordinate in a drawing\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TDrawingCoordinate</code></pre>

## Fields

|Name|Description|
|---|---|
|[CmToEmu](CmToEmu.md)|Returns how many EMUs in 1 cm\.<br />|
|[InchesToEmu](InchesToEmu.md)|Returns how many EMUs in 1 inch\.<br />|
|[PcToEmu](PcToEmu.md)|Returns how many EMUs in 1 pc\.<br />|
|[PiToEmu](PiToEmu.md)|Returns how many EMUs in 1 pi\.<br />|
|[PointsToEmu](PointsToEmu.md)|Returns how many EMUs in 1 point\.<br />|


## Constructors

|Name|Description|
|---|---|
|[TDrawingCoordinate](TDrawingCoordinate.md)|Creates a coordinate in Emus\. To use other units, use the "From\.\.\." methods of this struct\.<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)||
|[Equals](Equals.md)|Returns true if this instance has the same data as the object obj\.<br />|
|[FromCm](FromCm.md)|Creates a drawing coordinate from a measunement in centimeters\.<br />|
|[FromInches](FromInches.md)|Creates a drawing coordinate from a measurement in inches\.<br />|
|[FromMm](FromMm.md)|Creates a drawing coordinate from a measunement in milimeters\.<br />|
|[FromPoints](FromPoints.md)|Creates a drawing coordinate from a measunement in points\. \(1/72 of an inch\)|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object|
|[ToString](ToString.md)|Returns a string representing the measurement in cm\.<br />|


## Properties

|Name|Description|
|---|---|
|[Cm](Cm.md)|Value of the coordinate in cm|
|[Emu](Emu.md)|Value of the coordinate in EMUs \(English Metric Units\)|
|[Inches](Inches.md)|Value of the coordinate in inches|
|[Pixels](Pixels.md)|Value of the coordinate in pixels|
|[Points](Points.md)|Value of the coordinate in points|


