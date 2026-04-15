---
uid: TSVGBlip
description: TSVGBlip
---

# TSVGBlip Structure

Contains the data of an SVG image, when the blip is of SVG type\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TSVGBlip</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TSVGBlip](TSVGBlip.md)|**Overloaded<br />**  [TSVGBlip\(Byte\[\], Boolean\)](TSVGBlip.md#tsvgbliptsvgblipbyte-boolean)<br />  [TSVGBlip\(Byte\[\], String, String, Boolean\)](TSVGBlip.md#tsvgbliptsvgblipbyte-string-string-boolean)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Creates a deep\-copy of this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[ContentType](ContentType.md)|Content type for the image, like "image/jpeg"\.<br />|
|[Empty](Empty.md)|returns an empty TSVGBlip\.<br />|
|[ImageFileName](ImageFileName.md)|File name which will be used when saving the file inside the xlsx container\.<br />|
|[IsEmpty](IsEmpty.md)|Returns true if this svg doesn't have data\.<br />|
|[PictureData](PictureData.md)|Data of the SVG image\. This is normally UTF\-8 encoded\.<br />|


