---
uid: XlsFile.AddRadioButton
description: XlsFile.AddRadioButton
---

# XlsFile\.AddRadioButton Method

Adds a radio button to the active sheet\. Call [ExcelFile.AddGroupBox\(TClientAnchor, TRichString\)](../../FlexCel.Core/ExcelFile/AddGroupBox.md#excelfileaddgroupboxtclientanchor-trichstring) to insert a group box for grouping the radio buttons\.


## Remarks

Excel supports 2 types of radio buttons: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The radio buttons added by this method are of type internal\. ActiveX radio buttons are not supported\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddRadioButton(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> text, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the radio button\.|
||**text**|[TRichString](../../FlexCel.Core/TRichString/index.md)|Text for the radio button\.|
||**name**|String|Name of the inserted radio button\.|


## Returns

Object Index of the inserted radio button \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

