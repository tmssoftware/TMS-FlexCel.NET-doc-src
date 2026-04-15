---
uid: ExcelFile.DrawBorders
description: ExcelFile.DrawBorders
---

# ExcelFile\.DrawBorders Method

This method draws a border around a range of cells\.


## Remarks

This is just a shortcut for calling [SetCellFormat\(Int32, Int32, Int32, Int32, TFlxFormat, TFlxApplyFormat, Boolean\)](SetCellFormat.md#excelfilesetcellformatint32-int32-int32-int32-tflxformat-tflxapplyformat-boolean)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void DrawBorders(Int32 row1, Int32 col1, Int32 row2, Int32 col2, <a href="../TFlxBorderStyle.md">TFlxBorderStyle</a> borderStyle, <a href="../TExcelColor/index.md">TExcelColor</a> borderColor, Boolean exteriorBorders)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row1**|Int32|Row index of the top cell on the range \(1 based\)|
||**col1**|Int32|Column index of the left cell on the range \(1 based\)|
||**row2**|Int32|Row index of the bottom cell on the range \(1 based\)|
||**col2**|Int32|Column index of the right cell on the range \(1 based\)|
||**borderStyle**|[TFlxBorderStyle](../TFlxBorderStyle.md)|Style of the border to draw\.|
||**borderColor**|[TExcelColor](../TExcelColor/index.md)|Color of the border to draw\.|
||**exteriorBorders**|Boolean|When true, the format for the border will be applied only to the outer cells in the range\. This can be useful for example to draw a box around a range of cells, but not drawing borders inside the range\.<br />|


## See also

* [ExcelFile](../ExcelFile/index.md)

