---
uid: ExcelFile.SelectCell
description: ExcelFile.SelectCell
---

# ExcelFile\.SelectCell Method

Selects a single cell\. To select multiple cells, use [SelectCells](SelectCells.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SelectCell(Int32 row, Int32 col, Boolean scrollWindow)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row to select \(1 based\)|
||**col**|Int32|Column to select \(1 based\)|
||**scrollWindow**|Boolean|When true, window will scroll so the selected cell is visible\. This is equivalent to using [ScrollWindow\(Int32, Int32\)](ScrollWindow.md#excelfilescrollwindowint32-int32) method and is provided as a shortcut\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

