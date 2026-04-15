---
uid: TUIPen
description: TUIPen
---

# TUIPen Class

A pen used to draw into a canvas\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TUIPen: IDisposable</code></pre>

## Methods

|Name|Description|
|---|---|
|[Create](Create.md)|**Overloaded<br />**  [Create\(TUIColor\)](Create.md#tuipencreatetuicolor)<br />  [Create\(TUIColor, Double\)](Create.md#tuipencreatetuicolor-double)<br />|
|[Dispose](Dispose.md)|**Overloaded<br />**  [Dispose](Dispose.md#tuipendispose)<br />  [Dispose\(Boolean\)](Dispose.md#tuipendisposeboolean)<br />|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|Creates a UIPen from a given System\.&#8203;Drawing\.&#8203;Pen\. **Important: When you do an implicit conversion, the TUIPen will take ownership of the pen, and the original System\.Drawing\.Pen will be disposed when you dispose this class\.**|


## Properties

|Name|Description|
|---|---|
|[Color](Color.md)|Gets or sets the color of the pen\.<br />|
|[DashStyle](DashStyle.md)|Gets or sets the style of the pen\.<br />|
|[HeadArrow](HeadArrow.md)|Defines a start arrow for the lines\.<br />|
|[LineCap](LineCap.md)|Gets or sets the line cap of the pen\.<br />|
|[LineJoin](LineJoin.md)|Gets or sets the line join for the pen\.<br />|
|[MiterLimit](MiterLimit.md)|Gets or sets the miter limit for the pen\.<br />|
|[TailArrow](TailArrow.md)|Defines a start arrow for the lines\.<br />|
|[Width](Width.md)|Gets or sets the width of the pen\.<br />|
|[Zoom100](Zoom100.md)|Zoom used in the page\. This is used to calculate the minimum arrow size\.<br />|


