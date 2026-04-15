---
uid: TLinqDataTable
description: TLinqDataTable
---

# TLinqDataTable\<T> Class

An implementation of a VirtualDataTable using IEnumerator and Linq\.
This class is abstract so to use it you should inherit from it and override the needed methods\.
In normal cases you won't need to override this class, as FlexCel already has an implementation of it that deals with IEnumerator tables\. Inheriting from this class is only for very special cases\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract class TLinqDataTable&lt;T&gt;: <a href="../VirtualDataTable/index.md">VirtualDataTable</a>, <a href="../ILinqDataTable/index.md">ILinqDataTable</a></code></pre>

## Type Parameters

|Type Parameter|Description|
|---|---|
|**T**|Type of the class which is used as base for this datatable\.|


## Constructors

|Name|Description|
|---|---|
|[TLinqDataTable](TLinqDataTable.md)|**Overloaded<br />**  [TLinqDataTable\(String, VirtualDataTable, IQueryable\<T>\)](TLinqDataTable.md#tlinqdatatablettlinqdatatablestring-virtualdatatable-iqueryablet)<br />  [TLinqDataTable\(String, VirtualDataTable, IQueryable\<T>, TLinqDataTable\<T>, String\[\]\)](TLinqDataTable.md#tlinqdatatablettlinqdatatablestring-virtualdatatable-iqueryablet-tlinqdatatablet-string)<br />|


## Methods

|Name|Description|
|---|---|
|[CreateNewDataTable](CreateNewDataTable.md)|Override this method when inheriting from this class to return the correct object\.<br />To do so, you will need to create a constructor in your class with parameters \(aTableName, aCreator, aOrigTable, aFilters\), call the inherited constructor in this class with the same parameters, and then in this method create a new instance of your class with the above constructor\.<br />|
|[Dispose](Dispose.md)|Override this method on derived classes\.<br />|
|[FilterData](FilterData.md)|This method should return a new VirtualDataTable instance with the data filtered\. If RowFilter is null, this method should return a copy of the dataset with a different name\.<br />Note that you might have the same data with different states, so this method might be called more than once\.<br />|
|[FindOrigTableName](FindOrigTableName.md)|Original name of the table\. This will be used in relationships\.<br />|
|[GetColumn](GetColumn.md)|Returns a column identifier that you can later use on [VirtualDataTable&#8203;State.&#8203;Get&#8203;Value\(&#8203;&#8203;Int32\)](../VirtualDataTableState/GetValue.md#virtualdatatablestategetvalueint32)\.<br />Return \-1 if the column does not exist, and make sure this search is case insensitive\.<br />|
|[GetColumnCaption](GetColumnCaption.md)|Returns the column caption for a column identifier\. This method is used on generic dataset to write the header column\.<br />For most uses, [VirtualDataTable.&#8203;Get&#8203;Column&#8203;Name](../VirtualDataTable/GetColumnName.md) will be used\.<br />|
|[GetColumnName](GetColumnName.md)|Returns the column name for a column identifier\. This method is the reverse of [VirtualDataTable.&#8203;Get&#8203;Column](../VirtualDataTable/GetColumn.md)|
|[GetDetail](GetDetail.md)|Override this method if the table has linked tables that you can use for master detail relationships instead of normal relationships\. This is the case for example in Entity Framework\.<br />|
|[GetDistinct](GetDistinct.md)|Override this method to return a new VirtualDataSet with unique values\.<br />Note that the returned dataset will not have all the columns this one has, only the ones defined on "filterFields"|
|[GetRelationWith](GetRelationWith.md)|Override this method if the datatable has intrinsic relationships that you want to use\.<br />For example DataSets have DataRelationships, or Entity Framework tables are related as properties from the  master to the detail\. All those relationships that are not explicitly defined in the report should be returned here\.<br />|
|[HasDetail](HasDetail.md)|Returns true if the database has a linked datatable with name dataTableName\.<br />|


## Properties

|Name|Description|
|---|---|
|[ColumnCount](ColumnCount.md)|Returns the number of columns of the table\.<br />|
|[Data](Data.md)|Data on this table\. It might be null, if this table is linked to another\.<br />|
|[Fields](Fields.md)|Field definitions\.<br />|
|[Filters](Filters.md)|An array of filter strings that must be applied to this dataset\.<br />|
|[Locale](Locale.md)|Locale for this dataset\. This might be needed to create datatables with data and the same locale\.<br />|


