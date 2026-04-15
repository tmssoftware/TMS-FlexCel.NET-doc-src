---
uid: XlsFile.GetColFormat
description: XlsFile.GetColFormat
---

# XlsFile\.GetColFormat Method

## Overloads

* [XlsFile\.GetColFormat\(Int32\)](#xlsfilegetcolformatint32)
* [XlsFile\.GetColFormat\(Int32, Int32\)](#xlsfilegetcolformatint32-int32)

# XlsFile\.GetColFormat\(Int32\)
Gets the XF format for the specified column, \-1 if the column doesn't have format\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetColFormat(Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column index \(1\-based\)|


## Returns

XF format\.

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.GetColFormat\(Int32, Int32\)
Gets the XF format for the specified column, \-1 if the column doesn't have format\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetColFormat(Int32 sheet, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index \(1 based\)\.|
||**col**|Int32|Column index \(1\-based\)|


## Returns

XF format\.

## See also

* [XlsFile](../XlsFile/index.md)

