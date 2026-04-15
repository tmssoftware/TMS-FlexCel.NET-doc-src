---
uid: TCropArea
description: TCropArea
---

# TCropArea Class

Defines a cropping area for an image\. If the values are not zero, only a part of the image will display on Excel\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TCropArea: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TCropArea](TCropArea.md)|**Overloaded<br />**  [TCropArea](TCropArea.md#tcropareatcroparea)<br />  [TCropArea\(Int32, Int32, Int32, Int32\)](TCropArea.md#tcropareatcropareaint32-int32-int32-int32)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of this object|
|[EqualValues](EqualValues.md)|Returns true if both instances of the objects contain the same values\. Instances might be different, this method will return if their values are equal\. Instances can be null\.<br />|
|[IsEmpty](IsEmpty.md)|Returns true if all the coordinates are 0\.<br />|


## Properties

|Name|Description|
|---|---|
|[CropFromBottom](CropFromBottom.md)|How much to crop the image, in fractions of 65536 of the total image height\.<br />|
|[CropFromLeft](CropFromLeft.md)|How much to crop the image, in fractions of 65536 of the total image width\.<br />|
|[CropFromRight](CropFromRight.md)|How much to crop the image, in fractions of 65536 of the total image width\.<br />|
|[CropFromTop](CropFromTop.md)|How much to crop the image, in fractions of 65536 of the total image height\.<br />|


