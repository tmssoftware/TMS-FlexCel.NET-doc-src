---
uid: FontEmbedEventArgs
description: FontEmbedEventArgs
---

# FontEmbedEventArgs Class

Arguments passed on [FlexCelPdfExport.OnFontEmbed](../../FlexCel.Render/FlexCelPdfExport/OnFontEmbed.md)\.
Use this event to specify which fonts to embed and which fonts to ignore\. Note that unicode fonts will be  embedded no matter what you say here\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public class FontEmbedEventArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[FontEmbedEventArgs](FontEmbedEventArgs.md)|Creates a new Argument\.<br />|


## Properties

|Name|Description|
|---|---|
|[Embed](Embed.md)|Return true if you want to embed this font, false if you don't want to\. If you don't modify this value, the default will be used\.<br />|
|[InputFont](InputFont.md)|The font for which you need to return the data\.<br />|


