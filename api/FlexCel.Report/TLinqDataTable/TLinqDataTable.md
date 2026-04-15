---
uid: TLinqDataTable_T_.TLinqDataTable
description: TLinqDataTable<T>.TLinqDataTable
---

# TLinqDataTable\<T>\.TLinqDataTable Constructor

## Overloads

* [TLinqDataTable\<T>\.TLinqDataTable\(String, VirtualDataTable, IQueryable\<T>\)](#tlinqdatatablettlinqdatatablestring-virtualdatatable-iqueryablet)
* [TLinqDataTable\<T>\.TLinqDataTable\(String, VirtualDataTable, IQueryable\<T>, TLinqDataTable\<T>, String\[\]\)](#tlinqdatatablettlinqdatatablestring-virtualdatatable-iqueryablet-tlinqdatatablet-string)

# TLinqDataTable\<T>\.TLinqDataTable\(String, VirtualDataTable, IQueryable\<T>\)
Creates a new table with "tablename" name and a source data\.
Data can't be null when using this constructor\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">protected TLinqDataTable(String aTableName, <a href="../VirtualDataTable/index.md">VirtualDataTable</a> aCreatedBy, IQueryable&lt;T&gt; aData)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTableName**|String|Name of the table that will be created\.|
||**aCreatedBy**|[VirtualDataTable](../VirtualDataTable/index.md)|Table that created this table \(via a filter, distinct, etc\), or null if this table wasn't created from another VirtualDataTable\.|
||**aData**|IQueryable\<T>|Data\. Can't be null in this particular constructor\.|


## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

# TLinqDataTable\<T>\.TLinqDataTable\(String, VirtualDataTable, IQueryable\<T>, TLinqDataTable\<T>, String\[\]\)
This constructor is used to create a nested detail table\. Data might be null when calling this constructor when it will be read from the master table every time the master record changes\.
**IMPORTANT: When creating a descendant of this class, you always need to provide this constructor as it will be called automatically when creating filtered of detail tables\.**

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">protected TLinqDataTable(String aTableName, <a href="../VirtualDataTable/index.md">VirtualDataTable</a> aCreatedBy, IQueryable&lt;T&gt; aData, <a href="../TLinqDataTable/index.md">TLinqDataTable</a>&lt;T&gt; aOrigTable, String[] aFilters)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTableName**|String|Name for the new table\.|
||**aCreatedBy**|[VirtualDataTable](../VirtualDataTable/index.md)|Table that created this table \(via a filter, distinct, etc\), or null if this table wasn't created from another VirtualDataTable\.|
||**aData**|IQueryable\<T>|Data for the table\. Might be null if in a master\-detail relationship\.|
||**aOrigTable**|[TLinqDataTable](../TLinqDataTable/index.md)\<T>|Real table from where the data comes\. We will use this to find the relationships\.|
||**aFilters**|String\[\]|A string with all the filters that need to be applied to this table\.|


## See also

* [TLinqDataTable\<T>](../TLinqDataTable/index.md)

