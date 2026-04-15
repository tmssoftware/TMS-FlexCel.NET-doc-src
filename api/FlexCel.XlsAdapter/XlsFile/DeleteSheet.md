---
uid: XlsFile.DeleteSheet
description: XlsFile.DeleteSheet
---

# XlsFile\.DeleteSheet Method

Deletes sheet aSheet and aSheetCount\-1 sheets more to the right\.
It will change all formula references to that sheet to invalid, and might change the active sheet so it remains valid\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void DeleteSheet(Int32 aSheet, Int32 aSheetCount)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheet**|Int32|First sheet to delete \(1\-based\)\.|
||**aSheetCount**|Int32|The number of sheets to delete\.|


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.ClearSheet](../../FlexCel.Core/ExcelFile/ClearSheet.md)

