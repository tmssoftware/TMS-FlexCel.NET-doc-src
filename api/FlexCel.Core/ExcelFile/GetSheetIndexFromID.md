---
uid: ExcelFile.GetSheetIndexFromID
description: ExcelFile.GetSheetIndexFromID
---

# ExcelFile\.GetSheetIndexFromID Method

Returns the ActiveSheet for a stored [SheetID](SheetID.md)\.
You can use this method together with [SheetID](SheetID.md) to save and restore an ActiveSheet when you are adding or removing sheets\.


If the sheet ID doesn't exist, this method will return 0\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetSheetIndexFromID(Guid aSheetID)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetID**|Guid||


## See also

* [ExcelFile](../ExcelFile/index.md)

