---
uid: TShapeOptionList.AsSignedLong
description: TShapeOptionList.AsSignedLong
---

# TShapeOptionList\.AsSignedLong Method

Returns a long property if it exists, otherwise the default value\. Note: This method will return negative numbers if the number is bigger than 65536\.
To get an unsigned int, use [AsLong](AsLong.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int64 AsSignedLong(<a href="../TShapeOption.md">TShapeOption</a> key, Int64 Default)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**key**|[TShapeOption](../TShapeOption.md)|Property Name\.|
||**Default**|Int64|What to return if the property does not exist\.|


## See also

* [TShapeOptionList](../TShapeOptionList/index.md)

