---
uid: ExcelFile.AddComboBox
description: ExcelFile.AddComboBox
---

# ExcelFile\.AddComboBox Method

Adds a ComboBox to the active sheet\.


## Remarks

Excel supports 2 types of comboboxes: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The comboboxes added by this method are of type internal\. ActiveX comboboxes are not supported\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 AddComboBox(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, String name, <a href="../TCellAddress/index.md">TCellAddress</a> linkedCell, <a href="../TCellAddressRange/index.md">TCellAddressRange</a> inputRange, Int32 selectedItem)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the combobox\.|
||**name**|String|Name of the inserted combobox\.|
||**linkedCell**|[TCellAddress](../TCellAddress/index.md)|Cell that will be linked to the combobox\. Set this to null to not link any cell\.|
||**inputRange**|[TCellAddressRange](../TCellAddressRange/index.md)|Range of cells with the values that the combobox will display\.|
||**selectedItem**|Int32|Item that will be selected, starting at 1\. 0 means no selected item\.|


## Returns

Object Index of the inserted combobox \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

