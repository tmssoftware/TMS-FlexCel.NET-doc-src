---
uid: TBlip
description: TBlip
---

# TBlip Class

Picture and properties used in a Blip fill\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TBlip: IComparable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TBlip](TBlip.md)|Creates a new Blip\.<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is bigger than this, 0 if both objects are the same, and 1 if obj is smaller than this\.<br />|
|[Equals](Equals.md)|Returns true if this instance has the same data as the object obj\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object|


## Properties

|Name|Description|
|---|---|
|[CompressionState](CompressionState.md)|Specifies the compression state with which the picture is stored\. This allows the  application to specify the amount of compression that has been applied to a picture\.<br />|
|[ContentType](ContentType.md)|Content type for the image, like "image/jpeg"\.<br />|
|[ImageFileName](ImageFileName.md)|File name which will be used when saving the file inside the xlsx container\.<br />|
|[PictureData](PictureData.md)|Image data\.<br />|
|[SVGBlip](SVGBlip.md)|If the blip contains an SVG image, then the actual data of the SVG image is here\. In this case, PictureData contains a PNG render of the SVG image\.<br />|


