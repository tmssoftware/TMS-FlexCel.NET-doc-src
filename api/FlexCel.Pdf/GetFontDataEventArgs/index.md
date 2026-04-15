---
uid: GetFontDataEventArgs
description: GetFontDataEventArgs
---

# GetFontDataEventArgs Class

Arguments passed on [FlexCelPdfExport.GetFontData](../../FlexCel.Render/FlexCelPdfExport/GetFontData.md)\.
Use this event to provide font information for embedding\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public class GetFontDataEventArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[GetFontDataEventArgs](GetFontDataEventArgs.md)|Creates a new Argument\.<br />|


## Properties

|Name|Description|
|---|---|
|[Applied](Applied.md)|Set Applied = false if the font is not being processed by the event\.<br />|
|[FontData](FontData.md)|Return the full font file as a byte array here\.<br />|
|[InputFont](InputFont.md)|The font for which you need to return the data\.<br />|


