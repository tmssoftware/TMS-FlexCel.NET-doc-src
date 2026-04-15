---
uid: FlexCelAspExport
description: FlexCelAspExport
---

# FlexCelAspExport Class

A FlexCelHtmlExport specialized to export pages with FlexCelAspViewer\.
This class is mainly for internal use, there is no need to use it directly\.


## Syntax

**Namespace:** [FlexCel.AspNet](../index.md)

<pre><code class="lang-cs hljs">public class FlexCelAspExport: <a href="../../FlexCel.Render/FlexCelHtmlExport/index.md">FlexCelHtmlExport</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[FlexCelAspExport](FlexCelAspExport.md)|Constructs a new instance of FlexCelHtmlExport\.<br />|


## Methods

|Name|Description|
|---|---|
|[OnGetImageInformation](OnGetImageInformation.md)|Intercepts the original OnGetImageInformation event to provide the parameters for FlexCelAspExport\.<br />|
|[OnNamedRangeExport](OnNamedRangeExport.md)|Intercepts the original OnNamedRangeExport event to provide the parameters for FlexCelAspExport\.<br />|
|[OnSaveImage](OnSaveImage.md)|Intercepts the original OnGetSaveImage event to provide the parameters for FlexCelAspExport\.<br />|


## Properties

|Name|Description|
|---|---|
|[HasSaveImageEvent](HasSaveImageEvent.md)|Returns true if the viewer has a SaveImage event assigned\.<br />|


