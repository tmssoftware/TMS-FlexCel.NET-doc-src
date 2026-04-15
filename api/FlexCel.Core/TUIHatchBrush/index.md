---
uid: TUIHatchBrush
description: TUIHatchBrush
---

# TUIHatchBrush Class

A class representing a platform independent hatch brush\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TUIHatchBrush: <a href="../TUIBrush/index.md">TUIBrush</a></code></pre>

## Methods

|Name|Description|
|---|---|
|[Create](Create.md)|This method will return the appropriate Brush depending in the Graphics framework you are using to render images\.<br />|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|Creates a UIBrush from a given System\.&#8203;Drawing\.&#8203;Brush\. **Important: When you do an implicit conversion, the TUIBrush will take ownership of the brush, and the original System\.&#8203;Drawing\.&#8203;Brush will be disposed when you dispose this class\.**|


## Properties

|Name|Description|
|---|---|
|[BackgroundColor](BackgroundColor.md)|Background color for the pattern\.<br />|
|[ForegroundColor](ForegroundColor.md)|Foreground color for the pattern\.<br />|
|[HatchStyle](HatchStyle.md)|Hatch style for the pattern\.<br />|


