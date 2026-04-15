---
uid: ExcelFile.GetSheetSelected
description: ExcelFile.GetSheetSelected
---

# ExcelFile\.GetSheetSelected Method

Returns true if a sheet is selected, false otherwise\. Note that you might select many sheets in Excel by shift or ctrl\-clicking the sheet tabs\. Also note that when changing the [ActiveSheet](ActiveSheet.md), the sheet selected will be reset to the active sheet\.
So if you want to find out which sheets are selected in a file, you should call this method after opening the file but before changing the active sheet\.
This property can work in different windows depending on the value of [ActiveWindow](ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean GetSheetSelected(Int32 sheetIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheetIndex**|Int32|Sheet index for the tab we want to know if it is selected\. 1 based\.|


## Returns

True is the sheet is selected, false otherwise\.

## See also

* [ExcelFile](../ExcelFile/index.md)

