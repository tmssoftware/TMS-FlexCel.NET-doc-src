---
uid: TLinqDataTable_T_.CreateNewDataTable
description: TLinqDataTable<T>.CreateNewDataTable
---

# TLinqDataTable\<T>\.CreateNewDataTable Method

Override this method when inheriting from this class to return the correct object\.
To do so, you will need to create a constructor in your class with parameters \(aTableName, aCreator, aOrigTable, aFilters\), call the inherited constructor in this class with the same parameters, and then in this method create a new instance of your class with the above constructor\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">protected abstract <a href="../VirtualDataTable/index.md">VirtualDataTable</a> CreateNewDataTable(String aTableName, <a href="../VirtualDataTable/index.md">VirtualDataTable</a> aCreatedBy, IQueryable&lt;T&gt; aData, <a href="../TLinqDataTable/index.md">TLinqDataTable</a>&lt;T&gt; aOrigTable, String[] aFilters)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTableName**|String|Name for the new table\.|
||**aCreatedBy**|[VirtualDataTable](../VirtualDataTable/index.md)|Table that created this table \(via a filter, distinct, etc\), or null if this table wasn't created from another VirtualDataTable\.|
||**aData**|IQueryable\<T>|Data for the table\. Might be null if in a master detail relationship\.|
||**aOrigTable**|[TLinqDataTable](../TLinqDataTable/index.md)\<T>|Real table from where the data comes\. We will use this to find the relationships\.|
||**aFilters**|String\[\]|A string with all the filters that need to be applied to this table\.|


## Returns

A new instance of the class\.

## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

