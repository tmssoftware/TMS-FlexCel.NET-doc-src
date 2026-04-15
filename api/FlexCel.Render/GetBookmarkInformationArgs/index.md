---
uid: GetBookmarkInformationArgs
description: GetBookmarkInformationArgs
---

# GetBookmarkInformationArgs Class

Arguments passed on [FlexCelPdfExport.GetBookmarkInformation](../FlexCelPdfExport/GetBookmarkInformation.md),

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public class GetBookmarkInformationArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[GetBookmarkInformation&#8203;Args](GetBookmarkInformationArgs.md)|Creates a new Argument\.<br />|


## Properties

|Name|Description|
|---|---|
|[Bookmark](Bookmark.md)|Bookmark that we are about to include\.<br />|
|[CurrentPage](CurrentPage.md)|Page currently printing\. 0 means the global bookmark parent of all the sheets\.<br />|
|[CurrentPageInSheet](CurrentPageInSheet.md)|Page currently printing, relative to the active sheet\.<br />|
|[File](File.md)|The file with the pdf data\.<br />|


