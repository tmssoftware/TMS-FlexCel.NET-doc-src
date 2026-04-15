---
uid: TPartialExportState.SaveRelevantHeaders
description: TPartialExportState.SaveRelevantHeaders
---

# TPartialExportState\.SaveRelevantHeaders Method

This method is a middle ground between [SaveCss\(TextWriter\)](SaveCss.md#tpartialexportstatesavecsstextwriter) and [SaveFullHeaders](SaveFullHeaders.md)\.
It will output only the headers that you need to add to an existing HTML file in order to include the body in the body part\.
This means that the tags like \<html> are not included\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void SaveRelevantHeaders(TextWriter writer)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**writer**|TextWriter||


## See also

* [TPartialExportState](../TPartialExportState/index.md)

