---
uid: ExcelFile.SetFont
description: ExcelFile.SetFont
---

# ExcelFile\.SetFont Method

Sets the font definition for a given font index\. Normally it is of not use, \(you should use AddFont or AddFormat instead\) but could be used to change the default font format\. \(using SetFont\(0, font\); \)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetFont(Int32 fontIndex, <a href="../TFlxFont/index.md">TFlxFont</a> aFont)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fontIndex**|Int32|Font index\. 0\-based|
||**aFont**|[TFlxFont](../TFlxFont/index.md)|Font definition|


## See also

* [ExcelFile](../ExcelFile/index.md)

