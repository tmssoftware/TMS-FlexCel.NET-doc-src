---
uid: XlsFile.SetColFormat
description: XlsFile.SetColFormat
---

# XlsFile\.SetColFormat Method

## Overloads

* [XlsFile\.SetColFormat\(Int32, Int32, Boolean\)](#xlsfilesetcolformatint32-int32-boolean)
* [XlsFile\.SetColFormat\(Int32, Int32, Int32, Boolean\)](#xlsfilesetcolformatint32-int32-int32-boolean)
* [XlsFile\.SetColFormat\(Int32, TFlxFormat, TFlxApplyFormat, Boolean\)](#xlsfilesetcolformatint32-tflxformat-tflxapplyformat-boolean)

# XlsFile\.SetColFormat\(Int32, Int32, Boolean\)
Sets the format for an entire column\. If you want to set the format for more than one column, use [ExcelFile.SetColFormat\(Int32, Int32, Int32, Boolean\)](../../FlexCel.Core/ExcelFile/SetColFormat.md#excelfilesetcolformatint32-int32-int32-boolean) instead\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColFormat(Int32 col, Int32 XF, Boolean resetColumn)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column to set\.|
||**XF**|Int32|XF Format index\.|
||**resetColumn**|Boolean|When true, all existing cells on the column will be reset to this format\.<br />This is the standard Excel behavior and the recommended option\. If you don't care about existing cells,  you can speed up this method by setting it to false\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetColFormat\(Int32, Int32, Int32, Boolean\)
Sets the format for a range of columns\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColFormat(Int32 col1, Int32 col2, Int32 XF, Boolean resetColumn)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col1**|Int32|First column in the range to set\.|
||**col2**|Int32|Last column in the range to set\.|
||**XF**|Int32|XF Format index\.|
||**resetColumn**|Boolean|When true, all existing cells on the column will be reset to this format\.<br />This is the standard Excel behavior and the recommended option\. If you don't care about existing cells,  you can speed up this method by setting it to false\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetColFormat\(Int32, TFlxFormat, TFlxApplyFormat, Boolean\)
Sets the format characteristics specified in ApplyFormat for the entire column\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColFormat(Int32 col, <a href="../../FlexCel.Core/TFlxFormat/index.md">TFlxFormat</a> newFormat, <a href="../../FlexCel.Core/TFlxApplyFormat/index.md">TFlxApplyFormat</a> applyNewFormat, Boolean resetColumn)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column to set\.|
||**newFormat**|[TFlxFormat](../../FlexCel.Core/TFlxFormat/index.md)|Format to apply\.|
||**applyNewFormat**|[TFlxApplyFormat](../../FlexCel.Core/TFlxApplyFormat/index.md)|Indicates which properties of newFormat will be applied to the cells\.|
||**resetColumn**|Boolean|When true, all existing cells on the column will be reset to this format\.<br />This is the standard Excel behavior and the recommended option\. If you don't care about existing cells,  you can speed up this method by setting it to false\.|


## See also

* [XlsFile](../XlsFile/index.md)

