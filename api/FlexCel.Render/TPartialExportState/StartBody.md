---
uid: TPartialExportState.StartBody
description: TPartialExportState.StartBody
---

# TPartialExportState\.StartBody Method

Starts writing a body declaration\. After calling this method, you should call [SaveBody](SaveBody.md) for the parts you want to save, and end up with a call to [EndHtmlFile](EndHtmlFile.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void StartBody(TextWriter writer)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**writer**|TextWriter|TextWriter where we are going to save the results\.|


## See also

* [TPartialExportState](../TPartialExportState/index.md)

