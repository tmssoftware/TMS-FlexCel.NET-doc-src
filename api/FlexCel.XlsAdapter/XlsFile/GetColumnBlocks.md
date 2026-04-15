---
uid: XlsFile.GetColumnBlocks
description: XlsFile.GetColumnBlocks
---

# XlsFile\.GetColumnBlocks Method

This method returns a list of blocks of column information, grouped by columns that have the same properties\.
Since an xlsx file can have 16384 columns, querying every one of them might be slow\. With this method, if columns from 5 to 16384 are hidden, you will get a single block with firstCol = 5 and lastCol = 16384 that is hidden\. If you used [ExcelFile.GetColHidden](../../FlexCel.Core/ExcelFile/GetColHidden.md) instead you would have to call it 16384 times to get the same information\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TColumnBlock/index.md">TColumnBlock</a>[] GetColumnBlocks(Int32 sourceSheet, Int32 firstCol, Int32 lastCol)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sourceSheet**|Int32|Sheet where we want to read the columns\. Pass ActiveSheet if you want to read the current sheet\.|
||**firstCol**|Int32|First column of the range where we want to get information\. The first block returned might have a firstCol smaller than this value, if the block actually starts before in the file\.|
||**lastCol**|Int32|Last column of the range where we want to get information\. The last block returned might have a lastCol bigger than this value, if the block in the file continues after this column\.|


## Returns

A list of blocks of columns that include all the columns between firstCol and lastCol\. The blocks might include more columns outside the range too, and null columns inside the range will not be returned\. All blocks are sorted in ascending order\.

## See also

* [XlsFile](../XlsFile/index.md)

