---
uid: TUIGraphics_Implicit_Conversion
description: TUIGraphics Implicit Conversion
---

# TUIGraphics Implicit Conversion Operator

Creates a UIGraphics from a given System\.Drawing\.Graphics\. **Important: When you do an implicit conversion, the TUIBrush will take ownership of the brush, and the original System\.Drawing\.Brush will be disposed when you dispose this class\.**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIGraphics/index.md">TUIGraphics</a> op_Implicit(Graphics gr)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**gr**|Graphics||


## See also

* [TUIGraphics](../TUIGraphics/index.md)

