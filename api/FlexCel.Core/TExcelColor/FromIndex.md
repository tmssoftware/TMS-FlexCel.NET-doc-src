---
uid: TExcelColor.FromIndex
description: TExcelColor.FromIndex
---

# TExcelColor\.FromIndex Method

## Overloads

* [TExcelColor\.FromIndex\(Int32\)](#texcelcolorfromindexint32)
* [TExcelColor\.FromIndex\(Int32, Double\)](#texcelcolorfromindexint32-double)

# TExcelColor\.FromIndex\(Int32\)
Returns a color class with a specified color index\.
**For compatibility with old code, you can enter any index here\.** If the value is less than 1 or more than 56, it will assume automatic color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromIndex(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index to the color palette\. \(1 based\)|


## See also

* [TExcelColor](../TExcelColor/index.md)

# TExcelColor\.FromIndex\(Int32, Double\)
Returns a color class with a specified color index\.
**For compatibility with old code, you can enter any index here\.** If the value is less than 1 or more than 56, it will assume automatic color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromIndex(Int32 index, Double tint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index to the color palette\. \(1 based\)|
||**tint**|Double|Tint for the color\.<br /><br /><br /><br /><br />If you try to set a value less than \-1 it will be stored as \-1, and values bigger than 1 as 1\. No exceptions will be raised\.<br />|


## See also

* [TExcelColor](../TExcelColor/index.md)

