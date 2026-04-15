---
uid: XlsFile.GetRowFormat
description: XlsFile.GetRowFormat
---

# XlsFile\.GetRowFormat Method

## Overloads

* [XlsFile\.GetRowFormat\(Int32\)](#xlsfilegetrowformatint32)
* [XlsFile\.GetRowFormat\(Int32, Int32\)](#xlsfilegetrowformatint32-int32)

# XlsFile\.GetRowFormat\(Int32\)
Gets the XF format for the specified row, \-1 if the row doesn't have format\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetRowFormat(Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|


## Returns

XF format\.

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.GetRowFormat\(Int32, Int32\)
Gets the XF format for the specified row, \-1 if the row doesn't have format\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetRowFormat(Int32 sheet, Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index \(1 based\)\.|
||**row**|Int32|Row index \(1\-based\)|


## Returns

XF format\.

## See also

* [XlsFile](../XlsFile/index.md)

