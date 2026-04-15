---
uid: TPartialExportState.TPartialExportState
description: TPartialExportState.TPartialExportState
---

# TPartialExportState\.TPartialExportState Constructor

Creates a new instance of TPartialExportState\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public TPartialExportState(TextWriter aCssData, String aCssUrl)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aCssData**|TextWriter|TextWriter where an external CSS file will be stored\. If null, no CSS file will be created, even when a link to a external file might\.|
||**aCssUrl**|String|URL of the css file that will be linked to this file\. If null, all css information will be stored inside the html file\.|


## See also

* [TPartialExportState](../TPartialExportState/index.md)

