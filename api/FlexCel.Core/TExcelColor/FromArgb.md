---
uid: TExcelColor.FromArgb
description: TExcelColor.FromArgb
---

# TExcelColor\.FromArgb Method

## Overloads

* [TExcelColor\.FromArgb\(Int32\)](#texcelcolorfromargbint32)
* [TExcelColor\.FromArgb\(Int32, Double\)](#texcelcolorfromargbint32-double)
* [TExcelColor\.FromArgb\(Byte, Byte, Byte\)](#texcelcolorfromargbbyte-byte-byte)
* [TExcelColor\.FromArgb\(Byte, Byte, Byte, Double\)](#texcelcolorfromargbbyte-byte-byte-double)

# TExcelColor\.FromArgb\(Int32\)
Returns a Color class with the specified rgb color\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromArgb(Int32 argb)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**argb**|Int32|Color to set\.|


## See also

* [TExcelColor](../TExcelColor/index.md)

# TExcelColor\.FromArgb\(Int32, Double\)
Returns a Color class with the specified rgb color and with the specified tint\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromArgb(Int32 argb, Double tint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**argb**|Int32|Color to set\.|
||**tint**|Double|Tint for the color\.<br /><br /><br /><br /><br />If you try to set a value less than \-1 it will be stored as \-1, and values bigger than 1 as 1\. No exceptions will be raised\.<br />|


## See also

* [TExcelColor](../TExcelColor/index.md)

# TExcelColor\.FromArgb\(Byte, Byte, Byte\)
Returns a Color class with the specified rgb color and with the 0 tint\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromArgb(Byte r, Byte g, Byte b)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**r**|Byte|Red component of the color\.|
||**g**|Byte|Green component of the color\.|
||**b**|Byte|Blue component of the color\.|


## See also

* [TExcelColor](../TExcelColor/index.md)

# TExcelColor\.FromArgb\(Byte, Byte, Byte, Double\)
Returns a Color class with the specified rgb color and with the specified tint\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelColor/index.md">TExcelColor</a> FromArgb(Byte r, Byte g, Byte b, Double tint)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**r**|Byte|Red component of the color\.|
||**g**|Byte|Green component of the color\.|
||**b**|Byte|Blue component of the color\.|
||**tint**|Double|Tint for the color\.<br /><br /><br /><br /><br />If you try to set a value less than \-1 it will be stored as \-1, and values bigger than 1 as 1\. No exceptions will be raised\.<br />|


## See also

* [TExcelColor](../TExcelColor/index.md)

