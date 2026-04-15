---
uid: ExcelFile.GetColFormat
description: ExcelFile.GetColFormat
---

# ExcelFile\.GetColFormat Method

## Overloads

* [ExcelFile\.GetColFormat\(Int32\)](#excelfilegetcolformatint32)
* [ExcelFile\.GetColFormat\(Int32, Int32\)](#excelfilegetcolformatint32-int32)

# ExcelFile\.GetColFormat\(Int32\)
Gets the XF format for the specified column, \-1 if the column doesn't have format\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetColFormat(Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column index \(1\-based\)|


## Returns

XF format\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetColFormat\(Int32, Int32\)
Gets the XF format for the specified column, \-1 if the column doesn't have format\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetColFormat(Int32 sheet, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index \(1 based\)\.|
||**col**|Int32|Column index \(1\-based\)|


## Returns

XF format\.

## See also

* [ExcelFile](../ExcelFile/index.md)

