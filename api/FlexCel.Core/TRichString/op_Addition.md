---
uid: TRichString.Addition
description: TRichString.Addition
---

# TRichString\.Addition Operator

Concatenates two TRichString objects\. Be careful that formats will be preserved from s1 to s2\.
If s1 ends up in red, s2 will start with red too\. If you want to avoid this, make sure s2 has a font definition at character 0\. ALSO, MAKE SURE YOU ARE CONCATENATING RICH STRINGS FROM THE SAME WORKBOOK, SO FONT INDEXES ARE SIMILAR\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TRichString/index.md">TRichString</a> op_Addition(<a href="../TRichString/index.md">TRichString</a> s1, <a href="../TRichString/index.md">TRichString</a> s2)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**s1**|[TRichString](../TRichString/index.md)|First string to concatenate\.|
||**s2**|[TRichString](../TRichString/index.md)|Second string to concatenate\.|


## See also

* [TRichString](../TRichString/index.md)

