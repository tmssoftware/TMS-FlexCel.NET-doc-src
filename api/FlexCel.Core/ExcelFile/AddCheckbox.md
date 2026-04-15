---
uid: ExcelFile.AddCheckbox
description: ExcelFile.AddCheckbox
---

# ExcelFile\.AddCheckbox Method

## Overloads

* [ExcelFile\.AddCheckbox\(TClientAnchor, TRichString, TCheckboxState, TCellAddress\)](#excelfileaddcheckboxtclientanchor-trichstring-tcheckboxstate-tcelladdress)
* [ExcelFile\.AddCheckbox\(TClientAnchor, TRichString, TCheckboxState, TCellAddress, String\)](#excelfileaddcheckboxtclientanchor-trichstring-tcheckboxstate-tcelladdress-string)

# ExcelFile\.AddCheckbox\(TClientAnchor, TRichString, TCheckboxState, TCellAddress\)
Adds a checkbox to the active sheet\.


## Remarks

Excel supports 2 types of checkboxes: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The checkboxes added by this method are of type internal\. ActiveX checkboxes are not supported\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 AddCheckbox(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../TRichString/index.md">TRichString</a> text, <a href="../TCheckboxState.md">TCheckboxState</a> value, <a href="../TCellAddress/index.md">TCellAddress</a> linkedCell)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the checkbox\.|
||**text**|[TRichString](../TRichString/index.md)|Text for the checkbox\.|
||**value**|[TCheckboxState](../TCheckboxState.md)|Value of the checkbox\.|
||**linkedCell**|[TCellAddress](../TCellAddress/index.md)|Cell that will be linked to the checkbox\. If you don't want to link the checkbox to a cell, make this parameter null\.|


## Returns

Object Index of the inserted checkbox \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddCheckbox\(TClientAnchor, TRichString, TCheckboxState, TCellAddress, String\)
Adds a checkbox to the active sheet\.


## Remarks

Excel supports 2 types of checkboxes: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The checkboxes added by this method are of type internal\. ActiveX checkboxes are not supported\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 AddCheckbox(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../TRichString/index.md">TRichString</a> text, <a href="../TCheckboxState.md">TCheckboxState</a> value, <a href="../TCellAddress/index.md">TCellAddress</a> linkedCell, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the checkbox\.|
||**text**|[TRichString](../TRichString/index.md)|Text for the checkbox\.|
||**value**|[TCheckboxState](../TCheckboxState.md)|Value of the checkbox\.|
||**linkedCell**|[TCellAddress](../TCellAddress/index.md)|Cell that will be linked to the checkbox\. If you don't want to link the checkbox to a cell, make this parameter null\.|
||**name**|String|Name that will be given to the checkbox\.|


## Returns

Object Index of the inserted checkbox \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

