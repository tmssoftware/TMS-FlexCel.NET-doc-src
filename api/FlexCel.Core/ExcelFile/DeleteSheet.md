---
uid: ExcelFile.DeleteSheet
description: ExcelFile.DeleteSheet
---

# ExcelFile\.DeleteSheet Method

## Overloads

* [ExcelFile\.DeleteSheet\(Int32\)](#excelfiledeletesheetint32)
* [ExcelFile\.DeleteSheet\(String\)](#excelfiledeletesheetstring)
* [ExcelFile\.DeleteSheet\(Int32, Int32\)](#excelfiledeletesheetint32-int32)

# ExcelFile\.DeleteSheet\(Int32\)
Deletes the active sheet and aSheetCount\-1 sheets more to the right\.
It will change all formula references to that sheet to invalid, and might change the active sheet so it remains valid\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void DeleteSheet(Int32 aSheetCount)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetCount**|Int32|The number of sheets to delete from the active sheet\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [ClearSheet](ClearSheet.md)

# ExcelFile\.DeleteSheet\(String\)
Deletes the sheet with name aSheetName\.
It will change all formula references to that sheet to invalid, and might change the active sheet so it remains valid\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void DeleteSheet(String aSheetName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheetName**|String|The name of the sheet to delete\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [ClearSheet](ClearSheet.md)

# ExcelFile\.DeleteSheet\(Int32, Int32\)
Deletes sheet aSheet and aSheetCount\-1 sheets more to the right\.
It will change all formula references to that sheet to invalid, and might change the active sheet so it remains valid\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void DeleteSheet(Int32 aSheet, Int32 aSheetCount)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheet**|Int32|First sheet to delete \(1\-based\)\.|
||**aSheetCount**|Int32|The number of sheets to delete\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [ClearSheet](ClearSheet.md)

