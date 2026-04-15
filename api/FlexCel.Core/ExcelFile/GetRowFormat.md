---
uid: ExcelFile.GetRowFormat
description: ExcelFile.GetRowFormat
---

# ExcelFile\.GetRowFormat Method

## Overloads

* [ExcelFile\.GetRowFormat\(Int32\)](#excelfilegetrowformatint32)
* [ExcelFile\.GetRowFormat\(Int32, Int32\)](#excelfilegetrowformatint32-int32)

# ExcelFile\.GetRowFormat\(Int32\)
Gets the XF format for the specified row, \-1 if the row doesn't have format\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetRowFormat(Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|


## Returns

XF format\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetRowFormat\(Int32, Int32\)
Gets the XF format for the specified row, \-1 if the row doesn't have format\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetRowFormat(Int32 sheet, Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index \(1 based\)\.|
||**row**|Int32|Row index \(1\-based\)|


## Returns

XF format\.

## See also

* [ExcelFile](../ExcelFile/index.md)

