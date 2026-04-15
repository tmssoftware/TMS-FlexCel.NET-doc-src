---
uid: XlsFile.SetSheetSelected
description: XlsFile.SetSheetSelected
---

# XlsFile\.SetSheetSelected Method

This method will set a sheet tab as selected\. Note that this is different from [ExcelFile.ActiveSheet](../../FlexCel.Core/ExcelFile/ActiveSheet.md) in that you might have only a single active sheet, but you might select many tabs by ctrl\-clicking them\. Also note that whenever you change the [ExcelFile.ActiveSheet](../../FlexCel.Core/ExcelFile/ActiveSheet.md), the selected sheets will be reset to the active sheet only\. So if you want to save a file with more than one selected sheet, you should call this method **after** the last call to activesheet\.
This property can work in different windows depending on the value of [ExcelFile.ActiveWindow](../../FlexCel.Core/ExcelFile/ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetSheetSelected(Int32 sheetIndex, Boolean selected)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheetIndex**|Int32|Sheet index for the sheet we want to select or unselect\.\(1 based\)|
||**selected**|Boolean|If true the sheet will be selected, otherwise it will be unselected\.|


## See also

* [XlsFile](../XlsFile/index.md)

