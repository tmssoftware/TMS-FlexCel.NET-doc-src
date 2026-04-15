---
uid: XlsFile.DefaultRowHeight
description: XlsFile.DefaultRowHeight
---

# XlsFile\.DefaultRowHeight Property

The default height for empty rows, in Excel internal units\. \(1/20th of a point\)\. **IMPORTANT:** For this property to have any effect, you also need to set [ExcelFile.DefaultRowHeightAutomatic](../../FlexCel.Core/ExcelFile/DefaultRowHeightAutomatic.md) = false\.
To get the real default row height Excel will use when [ExcelFile.DefaultRowHeightAutomatic](../../FlexCel.Core/ExcelFile/DefaultRowHeightAutomatic.md) = true or [ExcelFile.DefaultRowHidden](../../FlexCel.Core/ExcelFile/DefaultRowHidden.md) = true use [ExcelFile.DefaultRowHeightVisual](../../FlexCel.Core/ExcelFile/DefaultRowHeightVisual.md)  See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.


## Remarks

Use [FlxConsts.RowMult](../../FlexCel.Core/FlxConsts/RowMult.md) to convert the internal units to pixels\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 DefaultRowHeight { get; set; }</code></pre>

## Examples



<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    double</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowHeightInPixels</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetRowHeight</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Row</span><span style="color:#000000;--shiki-dark:#D4D4D4">) / </span><span style="color:#001080;--shiki-dark:#9CDCFE">FlxConsts</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowMult</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

