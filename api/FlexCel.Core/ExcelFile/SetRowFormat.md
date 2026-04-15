---
uid: ExcelFile.SetRowFormat
description: ExcelFile.SetRowFormat
---

# ExcelFile\.SetRowFormat Method

## Overloads

* [ExcelFile\.SetRowFormat\(Int32, Int32\)](#excelfilesetrowformatint32-int32)
* [ExcelFile\.SetRowFormat\(Int32, Int32, Boolean\)](#excelfilesetrowformatint32-int32-boolean)
* [ExcelFile\.SetRowFormat\(Int32, TFlxFormat, TFlxApplyFormat, Boolean\)](#excelfilesetrowformatint32-tflxformat-tflxapplyformat-boolean)

# ExcelFile\.SetRowFormat\(Int32, Int32\)
Sets the XF format for the entire row\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetRowFormat(Int32 row, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|
||**XF**|Int32|XF format\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetRowFormat\(Int32, Int32, Boolean\)
Sets the XF format for the entire row\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetRowFormat(Int32 row, Int32 XF, Boolean resetRow)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|
||**XF**|Int32|XF format\.|
||**resetRow**|Boolean|When true, all existing cells on the row will be reset to this format\.<br />This is the standard Excel behavior and the recommended option\. If you don't care about existing cells,  you can speed up this method by setting it to false\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetRowFormat\(Int32, TFlxFormat, TFlxApplyFormat, Boolean\)
Sets the format characteristics specified in ApplyFormat for the entire row\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetRowFormat(Int32 row, <a href="../TFlxFormat/index.md">TFlxFormat</a> newFormat, <a href="../TFlxApplyFormat/index.md">TFlxApplyFormat</a> applyNewFormat, Boolean resetRow)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|
||**newFormat**|[TFlxFormat](../TFlxFormat/index.md)|Format to apply\.|
||**applyNewFormat**|[TFlxApplyFormat](../TFlxApplyFormat/index.md)|Indicates which properties of newFormat will be applied to the cells\.|
||**resetRow**|Boolean|When true, all existing cells on the row will be reset to this format\.<br />This is the standard Excel behavior and the recommended option\. If you don't care about existing cells,  you can speed up this method by setting it to false\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

