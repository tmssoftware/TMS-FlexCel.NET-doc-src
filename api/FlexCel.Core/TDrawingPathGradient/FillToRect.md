---
uid: TDrawingPathGradient.FillToRect
description: TDrawingPathGradient.FillToRect
---

# TDrawingPathGradient\.FillToRect Property

This element defines the "focus" rectangle for the center shade, specified relative to the fill tile rectangle\.

The center shade fills the entire tile except the margins specified by each attribute\.

Each edge of the center shade rectangle is defined by a percentage offset from the corresponding edge of the  tile rectangle\.  A positive percentage specifies an inset, while a negative percentage specifies an outset\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Nullable&lt;<a href="../TDrawingRelativeRect/index.md">TDrawingRelativeRect</a>&gt; FillToRect { get; }</code></pre>

## See also

* [TDrawingPathGradient](../TDrawingPathGradient/index.md)

