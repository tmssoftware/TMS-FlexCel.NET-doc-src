---
uid: XlsFile.DefaultColWidth
description: XlsFile.DefaultColWidth
---

# XlsFile\.DefaultColWidth Property

The default width for empty columns, in Excel internal units\. \(Character width of font 0 / 256\) See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.


## Remarks

Use [ExcelMetrics.ColMult](../../FlexCel.Core/ExcelMetrics/ColMult.md) to convert the internal units to pixels\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 DefaultColWidth { get; set; }</code></pre>

## Examples



<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    double</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColWidthInPixels</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetColWidth</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Col</span><span style="color:#000000;--shiki-dark:#D4D4D4">) / </span><span style="color:#001080;--shiki-dark:#9CDCFE">ExcelMetrics</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColMult</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

