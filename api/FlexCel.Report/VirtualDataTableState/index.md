---
uid: VirtualDataTableState
description: VirtualDataTableState
---

# VirtualDataTableState Class

A table that corresponds to a band on the report\.
Make sure you read **['Appendix virtual datasets' in the Reports Developer Guide](xref:ReportsDeveloperGuide#appendix-virtual-datasets)** for more information\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract class VirtualDataTableState: IDisposable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[VirtualDataTable&#8203;State](VirtualDataTableState.md)|Constructs a new VirtualDataTable&#8203;State with the specified name\. Note that you will not call this constructor directly, new VirtualDataTable&#8203;State instances will be created only by [VirtualDataTable.&#8203;Create&#8203;State](../VirtualDataTable/CreateState.md)|


## Destructors

|Name|Description|
|---|---|
|[Finalize](Finalize.md)|Finalizer for the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Dispose](Dispose.md)|**Overloaded<br />**  [Dispose](Dispose.md#virtualdatatablestatedispose)<br />  [Dispose\(Boolean\)](Dispose.md#virtualdatatablestatedisposeboolean)<br />|
|[Eof](Eof.md)|This method returns if we have reached the last record in the table\. The default implementation just sees if [Position](Position.md) = [RowCount](RowCount.md)\. If RowCount is slow and you have a  faster way to know if you are at the end, override this method\.<br />|
|[FilteredRowCount](FilteredRowCount.md)|This method will be called when a Split master wants to know how many records its detail has\. For example, if the detail has 30 records  and the split is at 10, the Split master will call this method to find out that it has to return 3 on its own record count\.<br />You need to filter the data here depending on the master detail relationships, but not on the splitLink\.<br />|
|[GetValue](GetValue.md)|**Overloaded<br />**  [GetValue\(Int32\)](GetValue.md#virtualdatatablestategetvalueint32)<br />  [GetValue\(Int32, Int32\)](GetValue.md#virtualdatatablestategetvalueint32-int32)<br />|
|[MoveFirst](MoveFirst.md)|This method is called when we want to move to the first record\.<br />You can always know the current record with [Position](Position.md)|
|[MoveMasterRecord](MoveMasterRecord.md)|This method will be called each time that the master datasource moves its position\. Use it to filter the data returned if this is used on a master\-detail relationship\.<br />|
|[MoveNext](MoveNext.md)|This method is called when we want to move to the next record\.<br />You can always know the current record with [Position](Position.md)|
|[TryAggregate](TryAggregate.md)|This method is used by the "AGGREGATE" tag in a FlexCel report to calculate the maximum/&#8203;minimum/&#8203;average/&#8203;etc of  the values in the table\. If you don't implement this method, FlexCel will still calculate those values by looping through the dataset, but if you have a faster way to do it \(like with a "select max\(field\) from table"\) then implement this method and return true\.<br />|


## Properties

|Name|Description|
|---|---|
|[Position](Position.md)|Returns the active row on the table\. \(0 based\)  You should use this value to return the values on [GetValue\(&#8203;&#8203;Int32\)](GetValue.md#virtualdatatablestategetvalueint32)|
|[RowCount](RowCount.md)|Returns the number of rows available on the dataset, for the current state\. Note that this method can be called many times, so it should be fast\.<br />Use a cache if necessary\. Do \*not\* use something like "return select count\(\*\) from table" here, it would be too slow\.<br />|
|[TableData](TableData.md)|The VirtualDataTable that created this instance\.<br />|
|[TableName](TableName.md)|Returns the table name assigned on the template to this dataset\. Note that this name is the one on the bands in the template\.<br />|


