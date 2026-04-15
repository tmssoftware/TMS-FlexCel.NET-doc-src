---
uid: XlsFile.AddComboBox
description: XlsFile.AddComboBox
---

# XlsFile\.AddComboBox Method

Adds a ComboBox to the active sheet\.


## Remarks

Excel supports 2 types of comboboxes: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The comboboxes added by this method are of type internal\. ActiveX comboboxes are not supported\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddComboBox(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, String name, <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> linkedCell, <a href="../../FlexCel.Core/TCellAddressRange/index.md">TCellAddressRange</a> inputRange, Int32 selectedItem)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the combobox\.|
||**name**|String|Name of the inserted combobox\.|
||**linkedCell**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|Cell that will be linked to the combobox\. Set this to null to not link any cell\.|
||**inputRange**|[TCellAddressRange](../../FlexCel.Core/TCellAddressRange/index.md)|Range of cells with the values that the combobox will display\.|
||**selectedItem**|Int32|Item that will be selected, starting at 1\. 0 means no selected item\.|


## Returns

Object Index of the inserted combobox \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

