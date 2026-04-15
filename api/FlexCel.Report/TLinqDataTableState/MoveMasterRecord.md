---
uid: TLinqDataTableState_T_.MoveMasterRecord
description: TLinqDataTableState<T>.MoveMasterRecord
---

# TLinqDataTableState\<T>\.MoveMasterRecord Method

This method will be called each time that the master datasource moves its position\. Use it to filter the data returned if this is used on a master\-detail relationship\.


## Remarks

You do not need to implement this method if you are not using Master\-Detail or Split relationships\.

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public override void MoveMasterRecord(<a href="../TMasterDetailLink/index.md">TMasterDetailLink</a>[] masterDetailLinks, <a href="../TSplitLink/index.md">TSplitLink</a> splitLink)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**masterDetailLinks**|[TMasterDetailLink](../TMasterDetailLink/index.md)\[\]|List of all the master tables that are related to this one\.<br />If there are no parents on this VirtualDataTableState, this will be an empty array, not null\.<br />Use it on [VirtualDataTableState.GetValue\(Int32\)](../VirtualDataTableState/GetValue.md#virtualdatatablestategetvalueint32) to filter the data and then return only the records that satisfy the master\-detail relationships on [VirtualDataTableState.GetValue\(Int32\)](../VirtualDataTableState/GetValue.md#virtualdatatablestategetvalueint32)|
||**splitLink**|[TSplitLink](../TSplitLink/index.md)|Parent Split table if this dataset is on a Split relationship, or null if there is none\.<br />Use it to know how many records you should retun on [VirtualDataTableState.RowCount](../VirtualDataTableState/RowCount.md)\. Note that a table might be on Master\-Detail relationship  \*and\* split relationship\. In this case you need to first filter the records that are on the master detail relationship, and then apply the split to them\.<br />|


## See also

* [TLinqDataTableState\<T>](../TLinqDataTableState/index.md)

