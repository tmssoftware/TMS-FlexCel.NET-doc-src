---
uid: XlsFile.AddListBox
description: XlsFile.AddListBox
---

# XlsFile\.AddListBox Method

Adds a ListBox to the active sheet\.


## Remarks

Excel supports 2 types of listboxes: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The listboxes added by this method are of type internal\. ActiveX listboxes are not supported\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddListBox(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, String name, <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> linkedCell, <a href="../../FlexCel.Core/TCellAddressRange/index.md">TCellAddressRange</a> inputRange, <a href="../../FlexCel.Core/TListBoxSelectionType.md">TListBoxSelectionType</a> selectionType, Int32 selectedItem)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the listbox\.|
||**name**|String|Name of the inserted listbox\.|
||**linkedCell**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|Cell that will be linked to the listbox\. Set this to null to not link any cell\.|
||**inputRange**|[TCellAddressRange](../../FlexCel.Core/TCellAddressRange/index.md)|Range of cells with the values that the listbox will display\.|
||**selectionType**|[TListBoxSelection&#8203;Type](../../FlexCel.Core/TListBoxSelectionType.md)|How items are selected in the listbox\.|
||**selectedItem**|Int32|Item that will be selected, starting at 1\. 0 means no selected item\.|


## Returns

Object Index of the inserted listbox \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

