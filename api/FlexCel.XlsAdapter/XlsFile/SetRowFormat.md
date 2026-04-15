---
uid: XlsFile.SetRowFormat
description: XlsFile.SetRowFormat
---

# XlsFile\.SetRowFormat Method

## Overloads

* [XlsFile\.SetRowFormat\(Int32, Int32, Boolean\)](#xlsfilesetrowformatint32-int32-boolean)
* [XlsFile\.SetRowFormat\(Int32, TFlxFormat, TFlxApplyFormat, Boolean\)](#xlsfilesetrowformatint32-tflxformat-tflxapplyformat-boolean)

# XlsFile\.SetRowFormat\(Int32, Int32, Boolean\)
Sets the XF format for the entire row\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetRowFormat(Int32 row, Int32 XF, Boolean resetRow)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|
||**XF**|Int32|XF format\.|
||**resetRow**|Boolean|When true, all existing cells on the row will be reset to this format\.<br />This is the standard Excel behavior and the recommended option\. If you don't care about existing cells,  you can speed up this method by setting it to false\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetRowFormat\(Int32, TFlxFormat, TFlxApplyFormat, Boolean\)
Sets the format characteristics specified in ApplyFormat for the entire row\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetRowFormat(Int32 row, <a href="../../FlexCel.Core/TFlxFormat/index.md">TFlxFormat</a> newFormat, <a href="../../FlexCel.Core/TFlxApplyFormat/index.md">TFlxApplyFormat</a> applyNewFormat, Boolean resetRow)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|
||**newFormat**|[TFlxFormat](../../FlexCel.Core/TFlxFormat/index.md)|Format to apply\.|
||**applyNewFormat**|[TFlxApplyFormat](../../FlexCel.Core/TFlxApplyFormat/index.md)|Indicates which properties of newFormat will be applied to the cells\.|
||**resetRow**|Boolean|When true, all existing cells on the row will be reset to this format\.<br />This is the standard Excel behavior and the recommended option\. If you don't care about existing cells,  you can speed up this method by setting it to false\.|


## See also

* [XlsFile](../XlsFile/index.md)

