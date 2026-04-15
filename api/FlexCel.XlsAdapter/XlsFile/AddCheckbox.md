---
uid: XlsFile.AddCheckbox
description: XlsFile.AddCheckbox
---

# XlsFile\.AddCheckbox Method

Adds a checkbox to the active sheet\.


## Remarks

Excel supports 2 types of checkboxes: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The checkboxes added by this method are of type internal\. ActiveX checkboxes are not supported\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddCheckbox(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> text, <a href="../../FlexCel.Core/TCheckboxState.md">TCheckboxState</a> value, <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> linkedCell, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the checkbox\.|
||**text**|[TRichString](../../FlexCel.Core/TRichString/index.md)|Text for the checkbox\.|
||**value**|[TCheckboxState](../../FlexCel.Core/TCheckboxState.md)|Value of the checkbox\.|
||**linkedCell**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|Cell that will be linked to the checkbox\. If you don't want to link the checkbox to a cell, make this parameter null\.|
||**name**|String|Name that will be given to the checkbox\.|


## Returns

Object Index of the inserted checkbox \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

