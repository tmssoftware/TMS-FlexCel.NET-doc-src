---
uid: XlsFile.GetCustomTableStyle
description: XlsFile.GetCustomTableStyle
---

# XlsFile\.GetCustomTableStyle Method

## Overloads

* [XlsFile\.GetCustomTableStyle\(String\)](#xlsfilegetcustomtablestylestring)
* [XlsFile\.GetCustomTableStyle\(Int32\)](#xlsfilegetcustomtablestyleint32)

# XlsFile\.GetCustomTableStyle\(String\)
Gets the custom table style with a given name\. If the name doesn't exist, this method returns null\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TCustomTableStyle/index.md">TCustomTableStyle</a> GetCustomTableStyle(String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name of the table style we want to retrieve\. Case insensitive: "NAME" is the same as "name"\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.GetCustomTableStyle\(Int32\)
Gets the custom table style at position index \(1 based\)\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TCustomTableStyle/index.md">TCustomTableStyle</a> GetCustomTableStyle(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Position for the custom style in the style table\. \(1 based\)\. If index is less than 0 or equal or bigger than [ExcelFile.CustomTableStyleCount](../../FlexCel.Core/ExcelFile/CustomTableStyleCount.md) then this method will throw an exception\.|


## See also

* [XlsFile](../XlsFile/index.md)

