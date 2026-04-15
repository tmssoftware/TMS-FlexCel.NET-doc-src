---
uid: ExcelFile.DeleteCustomTableStyle
description: ExcelFile.DeleteCustomTableStyle
---

# ExcelFile\.DeleteCustomTableStyle Method

## Overloads

* [ExcelFile\.DeleteCustomTableStyle\(Int32\)](#excelfiledeletecustomtablestyleint32)
* [ExcelFile\.DeleteCustomTableStyle\(String\)](#excelfiledeletecustomtablestylestring)

# ExcelFile\.DeleteCustomTableStyle\(Int32\)
Deletes an existing table style\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void DeleteCustomTableStyle(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Position of the table style to delete \(1 based\)\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.DeleteCustomTableStyle\(String\)
Deletes an existing table style given its name\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void DeleteCustomTableStyle(String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name of the table style to delete\. If the name doesn't exist, this method will throw an exception\.<br />Case insensitive: "NAME" is the same as "name"\.<br /><br />You can use [HasCustomTableStyle](HasCustomTableStyle.md) to check if a table style exists before deleting it\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

