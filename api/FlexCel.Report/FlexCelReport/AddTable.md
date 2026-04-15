---
uid: FlexCelReport.AddTable
description: FlexCelReport.AddTable
---

# FlexCelReport\.AddTable Method

## Overloads

* [FlexCelReport\.AddTable\(DataSet\)](#flexcelreportaddtabledataset)
* [FlexCelReport\.AddTable\(String, DataTable\)](#flexcelreportaddtablestring-datatable)
* [FlexCelReport\.AddTable\(String, DataView\)](#flexcelreportaddtablestring-dataview)
* [FlexCelReport\.AddTable\(DataSet, TDisposeMode\)](#flexcelreportaddtabledataset-tdisposemode)
* [FlexCelReport\.AddTable\(String, VirtualDataTable\)](#flexcelreportaddtablestring-virtualdatatable)
* [FlexCelReport\.AddTable\<T>\(String, IEnumerable\<T>\)](#flexcelreportaddtabletstring-ienumerablet)
* [FlexCelReport\.AddTable\(String, DataTable, TDisposeMode\)](#flexcelreportaddtablestring-datatable-tdisposemode)
* [FlexCelReport\.AddTable\(String, DataView, TDisposeMode\)](#flexcelreportaddtablestring-dataview-tdisposemode)
* [FlexCelReport\.AddTable\(String, VirtualDataTable, TDisposeMode\)](#flexcelreportaddtablestring-virtualdatatable-tdisposemode)
* [FlexCelReport\.AddTable\<T>\(String, IEnumerable\<T>, TDisposeMode\)](#flexcelreportaddtabletstring-ienumerablet-tdisposemode)

# FlexCelReport\.AddTable\(DataSet\)
Use this method to load all tables on a dataset at once\. This is equivalent to calling [AddTable\(String, DataTable\)](AddTable.md#flexcelreportaddtablestring-datatable) for each of the tables on the dataset\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(DataSet tables)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tables**|DataSet|Dataset containing the tables to add\.|


## Examples

See [AddTable\(String, DataTable\)](AddTable.md#flexcelreportaddtablestring-datatable) for an example\.

## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\(String, DataTable\)
Use this method to tell FlexCel which DataTables or DataViews are available for the report\. **Note:** If you don't know the tables before  running the report \(and you are not using User Tables or Direct SQL\) you can use the [LoadTable](LoadTable.md) event to load them in demand instead of using AddTable\.
This way you will only load the tables you need\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(String tableName, DataTable table)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|DataTable|Table that will be available to the report\.|


## Examples

To allow a report to use Customers and Orders tables, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Customers"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">CustomersDataTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add datatable Customers to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Orders"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">OrdersDataView</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add dataview OrdersDataView to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">MyDataSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add all the tables on MyDataSet to the report.</span></span>
<span class="line"></span></code></pre>



## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\(String, DataView\)
Use this method to tell FlexCel which DataTables or DataViews are available for the report\. **Note:** If you don't know the tables before  running the report \(and you are not using User Tables or Direct SQL\) you can use the [LoadTable](LoadTable.md) event to load them in demand instead of using AddTable\.
This way you will only load the tables you need\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(String tableName, DataView table)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|DataView|Table that will be available to the report\.|


## Examples

To allow a report to use Customers and Orders tables, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Customers"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">CustomersDataTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add datatable Customers to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Orders"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">OrdersDataView</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add dataview OrdersDataView to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">MyDataSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add all the tables on MyDataSet to the report.</span></span>
<span class="line"></span></code></pre>



## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\(DataSet, TDisposeMode\)
Use this method to load all tables on a dataset at once\. When disposeMode is DoNotDispose, this is equivalent to calling [AddTable\(String, DataTable\)](AddTable.md#flexcelreportaddtablestring-datatable) for each of the tables on the dataset\. If disposeMode is DisposeTable, this will make the same as calling AddTable\(\) with disposeTable equal to false for each table on the dataset\. And when finished, all the dataset will be disposed\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(DataSet tables, <a href="../TDisposeMode.md">TDisposeMode</a> disposeMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tables**|DataSet|Dataset containing the tables to add\.|
||**disposeMode**|[TDisposeMode](../TDisposeMode.md)|When disposeMode is TDisposeMode\.DisposeTable, FlexCel will take care of disposing this dataset after running the report\. Use it when adding datasets created on the fly, so you do not have to dispose them yourself\.|


## Examples

See [AddTable\(String, DataTable\)](AddTable.md#flexcelreportaddtablestring-datatable) for an example\.

## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\(String, VirtualDataTable\)
Use this method to add any custom object as a datasource for FlexCel\. Make sure to read ['Appendix virtual datasets' in the Reports Developer Guide](xref:ReportsDeveloperGuide#appendix-virtual-datasets)\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(String tableName, <a href="../VirtualDataTable/index.md">VirtualDataTable</a> table)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|[VirtualDataTable](../VirtualDataTable/index.md)|Table that will be available in the report\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\<T>\(String, IEnumerable\<T>\)
Use this method to add any IEnumerable as a datasource for FlexCel\. You can use this method to add LINQ tables\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable&lt;T&gt;(String tableName, IEnumerable&lt;T&gt; table)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|IEnumerable\<T>|Table that will be available in the report\.|


## Type Parameters

|Type Parameter|Description|
|---|---|
|**T**|Type of table being inserted\. It must implement IEnumerable\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\(String, DataTable, TDisposeMode\)
Use this method to tell FlexCel which DataTables or DataViews are available for the report\. **Note:** If you don't know the tables before  running the report \(and you are not using User Tables or Direct SQL\) you can use the [LoadTable](LoadTable.md) event to load them in demand instead of using AddTable\.
This way you will only load the tables you need\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(String tableName, DataTable table, <a href="../TDisposeMode.md">TDisposeMode</a> disposeMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|DataTable|Table that will be available to the report\.|
||**disposeMode**|[TDisposeMode](../TDisposeMode.md)|When disposeMode is TDisposeMode\.DisposeTable, FlexCel will take care of disposing this table after running the report\. Use it when adding tables created on the fly, so you do not have to dispose them yourself\.<br />|


## Examples

To allow a report to use Customers and Orders tables, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Customers"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">CustomersDataTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add datatable Customers to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Orders"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">OrdersDataView</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add dataview OrdersDataView to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">MyDataSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add all the tables on MyDataSet to the report.</span></span>
<span class="line"></span></code></pre>



## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\(String, DataView, TDisposeMode\)
Use this method to tell FlexCel which DataTables or DataViews are available for the report\. **Note:** If you don't know the tables before  running the report \(and you are not using User Tables or Direct SQL\) you can use the [LoadTable](LoadTable.md) event to load them in demand instead of using AddTable\.
This way you will only load the tables you need\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(String tableName, DataView table, <a href="../TDisposeMode.md">TDisposeMode</a> disposeMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|DataView|Table that will be available to the report\.|
||**disposeMode**|[TDisposeMode](../TDisposeMode.md)|When disposeMode is TDisposeMode\.DisposeTable, FlexCel will take care of disposing this table after running the report\. Use it when adding tables created on the fly, so you do not have to dispose them yourself\.<br />|


## Examples

To allow a report to use Customers and Orders tables, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Customers"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">CustomersDataTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add datatable Customers to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Orders"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">OrdersDataView</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add dataview OrdersDataView to the report.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">MyDataSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Add all the tables on MyDataSet to the report.</span></span>
<span class="line"></span></code></pre>



## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\(String, VirtualDataTable, TDisposeMode\)
Use this method to add any custom object as a datasource for FlexCel\. Make sure to read ['Appendix virtual datasets' in the Reports Developer Guide](xref:ReportsDeveloperGuide#appendix-virtual-datasets)\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable(String tableName, <a href="../VirtualDataTable/index.md">VirtualDataTable</a> table, <a href="../TDisposeMode.md">TDisposeMode</a> disposeMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|[VirtualDataTable](../VirtualDataTable/index.md)|Table that will be available in the report\.|
||**disposeMode**|[TDisposeMode](../TDisposeMode.md)|When disposeMode is TDisposeMode\.DisposeTable, FlexCel will take care of disposing this table after running the report\. Use it when adding tables created on the fly, so you do not have to dispose them yourself\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

# FlexCelReport\.AddTable\<T>\(String, IEnumerable\<T>, TDisposeMode\)
Use this method to add any IEnumerable as a datasource for FlexCel\. You can use this method to add LINQ tables\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void AddTable&lt;T&gt;(String tableName, IEnumerable&lt;T&gt; table, <a href="../TDisposeMode.md">TDisposeMode</a> disposeMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**tableName**|String|Name that the table will have on the report\.|
||**table**|IEnumerable\<T>|Table that will be available in the report\.|
||**disposeMode**|[TDisposeMode](../TDisposeMode.md)|When disposeMode is TDisposeMode\.DisposeTable, FlexCel will take care of disposing this table after running the report\. Use it when adding tables created on the fly, so you do not have to dispose them yourself\.|


## Type Parameters

|Type Parameter|Description|
|---|---|
|**T**|Type of the table\.|


## See also

* [FlexCelReport](../FlexCelReport/index.md)

