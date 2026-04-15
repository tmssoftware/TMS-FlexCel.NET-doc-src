---
uid: FlxConsts.RowMult
description: FlxConsts.RowMult
---

# FlxConsts.RowMult Field

Multiply by this number to convert pixels to excel row height units\.


## Remarks

1 Height unit= 1/20 pt\. 1pt=1/72 inch\.  At 96ppi, 1 Height Unit= 96/\(72\*20\)pixels \-> 1 pix=\(72\*20\)/96 = 15 Height units\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public const Double RowMult = 15</code></pre>

## Examples



<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    double</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowHeightInPixels</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetRowHeight</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Row</span><span style="color:#000000;--shiki-dark:#D4D4D4">) / </span><span style="color:#001080;--shiki-dark:#9CDCFE">FlxConsts</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowMult</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span></code></pre>



## See also

* [FlxConsts](../FlxConsts/index.md)

