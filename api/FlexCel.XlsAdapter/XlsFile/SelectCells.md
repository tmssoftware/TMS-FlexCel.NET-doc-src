---
uid: XlsFile.SelectCells
description: XlsFile.SelectCells
---

# XlsFile\.SelectCells Method

Selects a group of cells on a given pane\. If you just want to select just one cell, you can use the simpler method [ExcelFile.SelectCell](../../FlexCel.Core/ExcelFile/SelectCell.md) This property can work in different windows depending on the value of [ExcelFile.ActiveWindow](../../FlexCel.Core/ExcelFile/ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SelectCells(<a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a>[] cellRange)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**cellRange**|[TXlsCellRange](../../FlexCel.Core/TXlsCellRange/index.md)\[\]|Cells to select\.|


## See also

* [XlsFile](../XlsFile/index.md)

