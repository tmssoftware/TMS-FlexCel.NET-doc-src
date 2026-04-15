---
uid: GetBookmarkInformationArgs.GetBookmarkInformationArgs
description: GetBookmarkInformationArgs.GetBookmarkInformationArgs
---

# GetBookmarkInformationArgs\.GetBookmarkInformationArgs Constructor

Creates a new Argument\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public GetBookmarkInformationArgs(<a href="../../FlexCel.Pdf/PdfWriter/index.md">PdfWriter</a> aPdfWriter, Int32 aCurrentPage, Int32 aCurrentPageInSheet, <a href="../../FlexCel.Pdf/TBookmark/index.md">TBookmark</a> aBookmark)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPdfWriter**|[PdfWriter](../../FlexCel.Pdf/PdfWriter/index.md)|The file we are processing\.|
||**aCurrentPage**|Int32|The page that is being generated\. 0 means the global bookmark parent of all the sheets\.|
||**aCurrentPageInSheet**|Int32|The page that is being generated, relative to the sheet\.|
||**aBookmark**|[TBookmark](../../FlexCel.Pdf/TBookmark/index.md)|Bookmark that we are about to include\. you can customize it on this event\.|


## See also

* [GetBookmarkInformationArgs](../GetBookmarkInformationArgs/index.md)

