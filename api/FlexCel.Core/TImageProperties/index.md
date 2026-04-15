---
uid: TImageProperties
description: TImageProperties
---

# TImageProperties Class

Image information for a normal image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TImageProperties: <a href="../TBaseImageProperties/index.md">TBaseImageProperties</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TImageProperties](TImageProperties.md)|**Overloaded<br />**  [TImageProperties](TImageProperties.md#timagepropertiestimageproperties)<br />  [TImageProperties\(TClientAnchor, String\)](TImageProperties.md#timagepropertiestimagepropertiestclientanchor-string)<br />  [TImageProperties\(TClientAnchor, String, String\)](TImageProperties.md#timagepropertiestimagepropertiestclientanchor-string-string)<br />  [TImageProperties\(TClientAnchor, String, String, TCropArea\)](TImageProperties.md#timagepropertiestimagepropertiestclientanchor-string-string-tcroparea)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Performs a deep copy of the object\.<br />|
|[Dec](Dec.md)|Returns a COPY of the class with its coords decremented by 1\.<br />|
|[DecNoCopy](DecNoCopy.md)|Decrements the anchor of the image, and returns the SAME object\. This method doesn't clone the TImageProperties object\.<br />|
|[EqualValues](EqualValues.md)|Returns true if both instances of the objects contain the same values\. Instances might be different, this method will return if their values are equal\. Instances can be null\.<br />|
|[Inc](Inc.md)|Returns a COPY of the class with its coordinates incremented by 1\.<br />|
|[IncNoCopy](IncNoCopy.md)|Increments the anchor of the image, and returns the SAME object\. This method doesn't clone the TImageProperties object\.<br />|


## Properties

|Name|Description|
|---|---|
|[AltText](AltText.md)|Alternative Text\. This is the same as the "Alt Text" tab in the properties dialog for the image, and is used when exporting to HTML\.<br />|
|[Anchor](Anchor.md)|Image position|
|[IsCameraObject](IsCameraObject.md)|Returns true if this is a camera object|
|[ShapeName](ShapeName.md)|Name of the image\. It sets/gets the name of the shape for the image as you can see it on the names combobox\.<br />If you set it to null Excel will show a generic name, like "Picture 31"|
|[Title](Title.md)|Specifies the title \(caption\) of the current object\.<br />|


