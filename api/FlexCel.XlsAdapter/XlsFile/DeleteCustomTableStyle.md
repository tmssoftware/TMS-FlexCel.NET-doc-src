---
uid: XlsFile.DeleteCustomTableStyle
description: XlsFile.DeleteCustomTableStyle
---

# XlsFile\.DeleteCustomTableStyle Method

## Overloads

* [XlsFile\.DeleteCustomTableStyle\(Int32\)](#xlsfiledeletecustomtablestyleint32)
* [XlsFile\.DeleteCustomTableStyle\(String\)](#xlsfiledeletecustomtablestylestring)

# XlsFile\.DeleteCustomTableStyle\(Int32\)
Deletes an existing table style\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void DeleteCustomTableStyle(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Position of the table style to delete \(1 based\)\.|


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.DeleteCustomTableStyle\(String\)
Deletes an existing table style given its name\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void DeleteCustomTableStyle(String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name of the table style to delete\. If the name doesn't exist, this method will throw an exception\.<br />Case insensitive: "NAME" is the same as "name"\.<br /><br />You can use [ExcelFile.HasCustomTableStyle](../../FlexCel.Core/ExcelFile/HasCustomTableStyle.md) to check if a table style exists before deleting it\.|


## See also

* [XlsFile](../XlsFile/index.md)

