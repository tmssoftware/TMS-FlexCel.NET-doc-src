---
uid: ExcelFile.GetCustomTableStyle
description: ExcelFile.GetCustomTableStyle
---

# ExcelFile\.GetCustomTableStyle Method

## Overloads

* [ExcelFile\.GetCustomTableStyle\(String\)](#excelfilegetcustomtablestylestring)
* [ExcelFile\.GetCustomTableStyle\(Int32\)](#excelfilegetcustomtablestyleint32)

# ExcelFile\.GetCustomTableStyle\(String\)
Gets the custom table style with a given name\. If the name doesn't exist, this method returns null\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TCustomTableStyle/index.md">TCustomTableStyle</a> GetCustomTableStyle(String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name of the table style we want to retrieve\. Case insensitive: "NAME" is the same as "name"\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetCustomTableStyle\(Int32\)
Gets the custom table style at position index \(1 based\)\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TCustomTableStyle/index.md">TCustomTableStyle</a> GetCustomTableStyle(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Position for the custom style in the style table\. \(1 based\)\. If index is less than 0 or equal or bigger than [CustomTableStyleCount](CustomTableStyleCount.md) then this method will throw an exception\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

