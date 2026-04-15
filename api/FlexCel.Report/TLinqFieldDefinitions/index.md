---
uid: TLinqFieldDefinitions
description: TLinqFieldDefinitions
---

# TLinqFieldDefinitions\<T> Class

Holds a list of field definitions, used to find the fields in classes available to the report\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public class TLinqFieldDefinitions&lt;T&gt;</code></pre>

## Type Parameters

|Type Parameter|Description|
|---|---|
|**T**|Type of the field definition\.|


## Constructors

|Name|Description|
|---|---|
|[TLinqFieldDefinitions](TLinqFieldDefinitions.md)|Creates and initializes all the fields in the class\.<br />|


## Methods

|Name|Description|
|---|---|
|[ContainsColumn](ContainsColumn.md)|Returns true if the dataset contains a given column\.<br />|
|[GetColumn](GetColumn.md)|Returns the index for a field given its name\. Note that for nested fields, this number might be  bigger than [ColumnCount](ColumnCount.md)|
|[GetColumnName](GetColumnName.md)|Returns the name for a field given its index\. Note that for nested fields, this number might be  bigger than [ColumnCount](ColumnCount.md)|
|[GetProperties](GetProperties.md)|**Overloaded<br />**  [GetProperties\(Int32\)](GetProperties.md#tlinqfielddefinitionstgetpropertiesint32)<br />  [GetProperties\(String, String\)](GetProperties.md#tlinqfielddefinitionstgetpropertiesstring-string)<br />|
|[GetValue](GetValue.md)|Returns the value of the field for a given object\.<br />|
|[TryGetColumn](TryGetColumn.md)|Returns the index for a field given its name\. Note that for nested fields, this number might be  bigger than [ColumnCount](ColumnCount.md)|


## Properties

|Name|Description|
|---|---|
|[ColumnCount](ColumnCount.md)|Number of first\-class fields in the class\. \(doesn't include nested ones like "Employee\.Name"\)|
|[ExtraExpressions](ExtraExpressions.md)|Expressions added at runtime, to support nested properties like a\.b\.c|
|[ExtraFields](ExtraFields.md)|Definitions added on runtime, to support nested fields like Employee\.Name|
|[ExtraNames](ExtraNames.md)|Returns the nested fields with dots, like field1\.field2\.<br />|
|[ExtraProperties](ExtraProperties.md)|Properties for nested field\.<br />|
|[FieldExpressions](FieldExpressions.md)|A list of compiled field expressions that can be used to find the values of the fields without using reflection\.<br />|
|[Fields](Fields.md)|Type definitions for the properties of the class this table holds\.<br />|
|[FieldsByName](FieldsByName.md)|A dictionary to find the field position in the [Fields](Fields.md) or [ExtraFields](ExtraFields.md) array given its name\.<br />|
|[this\[\]](this.md)|Returns the properties of the field at index\.<br />|


