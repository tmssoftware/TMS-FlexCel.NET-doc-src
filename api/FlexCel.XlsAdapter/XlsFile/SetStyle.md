---
uid: XlsFile.SetStyle
description: XlsFile.SetStyle
---

# XlsFile\.SetStyle Method

Modifies an existing style if name already exists, or creates a new style if it doesn't\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetStyle(String name, <a href="../../FlexCel.Core/TFlxFormat/index.md">TFlxFormat</a> fmt)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name for the style\. It might be a user defined name, or a built\-in name\. You can get a list of built\-in names with [ExcelFile.GetBuiltInStyleName](../../FlexCel.Core/ExcelFile/GetBuiltInStyleName.md)|
||**fmt**|[TFlxFormat](../../FlexCel.Core/TFlxFormat/index.md)|The new style definition\.|


## See also

* [XlsFile](../XlsFile/index.md)

