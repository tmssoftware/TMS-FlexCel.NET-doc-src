---
uid: ExcelFile.AddRadioButton
description: ExcelFile.AddRadioButton
---

# ExcelFile\.AddRadioButton Method

## Overloads

* [ExcelFile\.AddRadioButton\(TClientAnchor, TRichString\)](#excelfileaddradiobuttontclientanchor-trichstring)
* [ExcelFile\.AddRadioButton\(TClientAnchor, TRichString, String\)](#excelfileaddradiobuttontclientanchor-trichstring-string)

# ExcelFile\.AddRadioButton\(TClientAnchor, TRichString\)
Adds a radio button to the active sheet\. Call [AddGroupBox\(TClientAnchor, TRichString\)](AddGroupBox.md#excelfileaddgroupboxtclientanchor-trichstring) to insert a group box for grouping the radio buttons\.


## Remarks

Excel supports 2 types of radio buttons: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The radio buttons added by this method are of type internal\. ActiveX radio buttons are not supported\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 AddRadioButton(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../TRichString/index.md">TRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the radio button\.|
||**text**|[TRichString](../TRichString/index.md)|Text for the radio button\.|


## Returns

Object Index of the inserted radio button \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddRadioButton\(TClientAnchor, TRichString, String\)
Adds a radio button to the active sheet\. Call [AddGroupBox\(TClientAnchor, TRichString\)](AddGroupBox.md#excelfileaddgroupboxtclientanchor-trichstring) to insert a group box for grouping the radio buttons\.


## Remarks

Excel supports 2 types of radio buttons: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The radio buttons added by this method are of type internal\. ActiveX radio buttons are not supported\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 AddRadioButton(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../TRichString/index.md">TRichString</a> text, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the radio button\.|
||**text**|[TRichString](../TRichString/index.md)|Text for the radio button\.|
||**name**|String|Name of the inserted radio button\.|


## Returns

Object Index of the inserted radio button \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

