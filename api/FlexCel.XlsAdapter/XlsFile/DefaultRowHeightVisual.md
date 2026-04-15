---
uid: XlsFile.DefaultRowHeightVisual
description: XlsFile.DefaultRowHeightVisual
---

# XlsFile\.DefaultRowHeightVisual Method

The default height for empty rows, in Excel internal units\. \(1/20th of a point\)\. Different from [ExcelFile.DefaultRowHeight](../../FlexCel.Core/ExcelFile/DefaultRowHeight.md) this property returns the actual row height as Excel will show it, considering [ExcelFile.DefaultRowHidden](../../FlexCel.Core/ExcelFile/DefaultRowHidden.md) and [ExcelFile.DefaultRowHeightAutomatic](../../FlexCel.Core/ExcelFile/DefaultRowHeightAutomatic.md)\.
See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.


## Remarks

Use [FlxConsts.RowMult](../../FlexCel.Core/FlxConsts/RowMult.md) to convert the internal units to pixels\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 DefaultRowHeightVisual(Boolean useDefaultRowHeightAutomatic)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**useDefaultRowHeightAutomatic**|Boolean|If false, the property [ExcelFile.DefaultRowHeightAutomatic](../../FlexCel.Core/ExcelFile/DefaultRowHeightAutomatic.md) will be ignored and considered false\.<br />In many cases you will prefer to use the default row height stored in the file, even if DefaultRowHeightAutomatic is true\.|


## Examples



<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    double</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowHeightInPixels</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetRowHeight</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Row</span><span style="color:#000000;--shiki-dark:#D4D4D4">) / </span><span style="color:#001080;--shiki-dark:#9CDCFE">FlxConsts</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowMult</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

