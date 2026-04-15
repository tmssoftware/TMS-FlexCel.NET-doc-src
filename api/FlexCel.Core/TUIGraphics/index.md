---
uid: TUIGraphics
description: TUIGraphics
---

# TUIGraphics Class

This class represents a native canvas for drawing\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TUIGraphics: IDisposable</code></pre>

## Methods

|Name|Description|
|---|---|
|[Clear](Clear.md)|Clears the image to a color\.<br />|
|[Dispose](Dispose.md)|**Overloaded<br />**  [Dispose](Dispose.md#tuigraphicsdispose)<br />  [Dispose\(Boolean\)](Dispose.md#tuigraphicsdisposeboolean)<br />|
|[FromImage](FromImage.md)|Gets the graphics context from an image\.<br />|
|[SetMode](SetMode.md)|Sets the interpolation and smoothing modes\.<br />|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|Creates a UIGraphics from a given System\.&#8203;Drawing\.&#8203;Graphics\. **Important: When you do an implicit conversion, the TUIBrush will take ownership of the brush, and the original System\.&#8203;Drawing\.&#8203;Brush will be disposed when you dispose this class\.**|


