---
uid: XlsFile.GetSheetIndexFromID
description: XlsFile.GetSheetIndexFromID
---

# XlsFile\.GetSheetIndexFromID Method

Returns the ActiveSheet for a stored [ExcelFile.SheetID](../../FlexCel.Core/ExcelFile/SheetID.md)\.
You can use this method together with [ExcelFile.SheetID](../../FlexCel.Core/ExcelFile/SheetID.md) to save and restore an ActiveSheet when you are adding or removing sheets\.


If the sheet ID doesn't exist, this method will return 0\.




## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetSheetIndexFromID(Guid aSheetID)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetID**|Guid||


## See also

* [XlsFile](../XlsFile/index.md)

