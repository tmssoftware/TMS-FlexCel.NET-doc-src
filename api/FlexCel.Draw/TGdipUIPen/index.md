---
uid: TGdipUIPen
description: TGdipUIPen
---

# TGdipUIPen Class

Encapsulation of a GDI\+ pen

## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class TGdipUIPen: <a href="../../FlexCel.Core/TUIPen/index.md">TUIPen</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGdipUIPen](TGdipUIPen.md)|Creates a new UIPen which encapsulates an existing GDI\+ Pen\. Note that if you are encapsulating a pen from Pens\.Color class, you need to pass false in aNeedsDispose, since this class shouldn't dispose the pen when disposing the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Dispose](Dispose.md)|Override this method to dispose your own objects in your descending classes\.<br />|
|[GetDashPattern](GetDashPattern.md)|Converts the dashstyle\.<br />|
|[GetStyle](GetStyle.md)|Converts the dashstyle\.<br />|


## Properties

|Name|Description|
|---|---|
|[Color](Color.md)|Gets or sets the color of the pen\.<br />|
|[DashStyle](DashStyle.md)|Gets or sets the style of the pen\.<br />|
|[Handle](Handle.md)|Returns the encapsulated Pen object\.<br />|
|[HeadArrow](HeadArrow.md)|Defines a start arrow for the lines\.<br />|
|[LineCap](LineCap.md)|Gets or sets the line cap of the pen\.<br />|
|[LineJoin](LineJoin.md)|Gets or sets the line join for the pen\.<br />|
|[MiterLimit](MiterLimit.md)|Gets or sets the miter limit for the pen\.<br />|
|[TailArrow](TailArrow.md)|Defines a start arrow for the lines\.<br />|
|[Width](Width.md)|Gets or sets the width of the pen\.<br />|


