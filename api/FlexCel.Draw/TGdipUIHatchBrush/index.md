---
uid: TGdipUIHatchBrush
description: TGdipUIHatchBrush
---

# TGdipUIHatchBrush Class

A GDI\+ Hatch brush\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public class TGdipUIHatchBrush: <a href="../../FlexCel.Core/TUIHatchBrush/index.md">TUIHatchBrush</a>, <a href="../IGdipUIBrush/index.md">IGdipUIBrush</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGdipUIHatchBrush](TGdipUIHatchBrush.md)|Creates a new UIHatchBrush which encapsulates an existing GDI\+ HatchBrush\. Note that if you are encapsulating a brush from Brushes\.Color class, you need to pass false in aNeedsDispose, since this class shouldn't dispose the brush when disposing the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Dispose](Dispose.md)|Override this method to dispose your own objects in your descending classes\.<br />|
|[GetHatchStyle](GetHatchStyle.md)|**Overloaded<br />**  [GetHatchStyle\(TUIHatchStyle\)](GetHatchStyle.md#tgdipuihatchbrushgethatchstyletuihatchstyle)<br />  [GetHatchStyle\(HatchStyle\)](GetHatchStyle.md#tgdipuihatchbrushgethatchstylehatchstyle)<br />|


## Properties

|Name|Description|
|---|---|
|[BackgroundColor](BackgroundColor.md)|Background color for the pattern\.<br />|
|[ForegroundColor](ForegroundColor.md)|Foreground color for the pattern\.<br />|
|[Handle](Handle.md)|Native brush\.<br />|
|[HatchStyle](HatchStyle.md)|Hatch style for the pattern\.<br />|


