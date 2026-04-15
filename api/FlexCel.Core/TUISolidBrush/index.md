---
uid: TUISolidBrush
description: TUISolidBrush
---

# TUISolidBrush Class

A solid brush with a single color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TUISolidBrush: <a href="../TUIBrush/index.md">TUIBrush</a></code></pre>

## Methods

|Name|Description|
|---|---|
|[Create](Create.md)|This is a factory method that will create the correct brush depending in what UI framework you are using\. \(TUISolidBrush is an abstract class\)|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|Creates a UIBrush from a given System\.&#8203;Drawing\.&#8203;Brush\. **Important: When you do an implicit conversion, the TUIBrush will take ownership of the brush, and the original System\.&#8203;Drawing\.&#8203;Brush will be disposed when you dispose this class\.**|


## Properties

|Name|Description|
|---|---|
|[Color](Color.md)|Returns the color of the brush\.<br />|


