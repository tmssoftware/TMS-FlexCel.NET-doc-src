---
uid: PdfWriter.GetMatrix
description: PdfWriter.GetMatrix
---

# PdfWriter\.GetMatrix Method

Returns the drawing matrix in use\. The elements in this matrix are similar to the ones returned by "System\.Drawing\.Drawing2D\.Matrix\.Elements" and have the same meaning\.
**Important remark\. This matrix is the real one, and does not consider things like [YAxisGrowsDown](YAxisGrowsDown.md) or [Scale](Scale.md)\.** You will probably want to use [Transform\(TPointF\)](Transform.md#pdfwritertransformtpointf) to find out the coordinates of a point\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public Double[] GetMatrix()</code></pre>

## See also

* [PdfWriter](../PdfWriter/index.md)

