---
uid: FlexCelSVGExport.SaveAsImage
description: FlexCelSVGExport.SaveAsImage
---

# FlexCelSVGExport\.SaveAsImage Method

Saves the current Excel file on an SVG image stream\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void SaveAsImage(Action&lt;<a href="../SVGExportParameters/index.md">SVGExportParameters</a>&gt; saveParameters)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**saveParameters**|Action\<[SVGExportParameters](../SVGExportParameters/index.md)>|Action that will be called once for every page to export\. When this action is called you can  assign a file name for the image, a title and description, cancel the export, etc\.|


## See also

* [FlexCelSVGExport](../FlexCelSVGExport/index.md)

