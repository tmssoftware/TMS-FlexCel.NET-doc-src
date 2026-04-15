---
uid: ExcelFile.DumpKeepRowsTogetherLevels
description: ExcelFile.DumpKeepRowsTogetherLevels
---

# ExcelFile\.DumpKeepRowsTogetherLevels Method

This method is used for debugging intelligent page breaks \(see ['Intelligent page breaks' in the Api Developer Guide](xref:ApiDeveloperGuide#intelligent-page-breaks)\.
It will read the keep\-together level for every row ad write it at the column "col"\. Note that the contents of col will be overwritten\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void DumpKeepRowsTogetherLevels(Int32 col, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column where the keep\-together levels will be written \(1 based\)\. Existing data in the column will be overwritten\.|
||**XF**|Int32|Format for the cells that will be written\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

