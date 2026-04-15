---
uid: ExcelFile.SetStyle
description: ExcelFile.SetStyle
---

# ExcelFile\.SetStyle Method

Modifies an existing style if name already exists, or creates a new style if it doesn't\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetStyle(String name, <a href="../TFlxFormat/index.md">TFlxFormat</a> fmt)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name for the style\. It might be a user defined name, or a built\-in name\. You can get a list of built\-in names with [GetBuiltInStyleName](GetBuiltInStyleName.md)|
||**fmt**|[TFlxFormat](../TFlxFormat/index.md)|The new style definition\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

