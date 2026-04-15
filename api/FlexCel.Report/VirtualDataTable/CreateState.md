---
uid: VirtualDataTable.CreateState
description: VirtualDataTable.CreateState
---

# VirtualDataTable\.CreateState Method

Creates a VirtualDataSetState to be used in a report\. Make sure you override this method on your derived classes and point it to the correct VirtualDataSet descendant\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../VirtualDataTableState/index.md">VirtualDataTableState</a> CreateState(String sort, <a href="../TMasterDetailLink/index.md">TMasterDetailLink</a>[] masterDetailLinks, <a href="../TSplitLink/index.md">TSplitLink</a> splitLink)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sort**|String|A string showing how to sort this dataset\. This string might be null, empty, or whatever the user wrote on the config sheet\.|
||**masterDetailLinks**|[TMasterDetailLink](../TMasterDetailLink/index.md)\[\]|A list of the the master datatables and relation fields on the bands outside this one\.<br />You can pass this parameter to the VirtualDataSetState so it can create indexes on the required fields\.<br />This parameter will be an empty array if no master detail relationships apply to the VirtualDataSetState, but it will not be null\.<br />|
||**splitLink**|[TSplitLink](../TSplitLink/index.md)|A link to a parent Split datasource with the number of records to split, or null if there is no parent split datasource\.|


## See also

* [VirtualDataTable](../VirtualDataTable/index.md)

