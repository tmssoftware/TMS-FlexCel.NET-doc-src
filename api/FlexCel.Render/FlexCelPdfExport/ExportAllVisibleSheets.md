---
uid: FlexCelPdfExport.ExportAllVisibleSheets
description: FlexCelPdfExport.ExportAllVisibleSheets
---

# FlexCelPdfExport\.ExportAllVisibleSheets Method

## Overloads

* [FlexCelPdfExport\.ExportAllVisibleSheets\(Boolean, String\)](#flexcelpdfexportexportallvisiblesheetsboolean-string)
* [FlexCelPdfExport\.ExportAllVisibleSheets\(String, Boolean, String\)](#flexcelpdfexportexportallvisiblesheetsstring-boolean-string)

# FlexCelPdfExport\.ExportAllVisibleSheets\(Boolean, String\)
This method will export all the visible sheets on an xls file to pdf\.
Different than calling ExportSheet for each sheet, this method can keep the page number growing on each sheet, without resetting it\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public virtual void ExportAllVisibleSheets(Boolean resetPageNumberOnEachSheet, String bookmarkName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**resetPageNumberOnEachSheet**|Boolean|If true, each new sheet will reset the page number shown on Excel headers and footers\.|
||**bookmarkName**|String|If not null, each sheet will be added as an entry on the Bookmarks in the pdf file, under the name specified here\.<br />If you want the Bookmark window to be visible when you open the pdf file, set [PdfWriter.PageLayout](../../FlexCel.Pdf/PdfWriter/PageLayout.md) = [TPageLayout](../../FlexCel.Pdf/TPageLayout.md)  Also, use the [GetBookmarkInformation](GetBookmarkInformation.md) event to further customize what goes in each of the entries\.<br />|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

# FlexCelPdfExport\.ExportAllVisibleSheets\(String, Boolean, String\)
This method will export all the visible sheets on an xls file to pdf\.
This method is a shortcut for creating a filestream, calling [BeginExport](BeginExport.md) on the filestream, calling [ExportAllVisibleSheets\(Boolean, String\)](ExportAllVisibleSheets.md#flexcelpdfexportexportallvisiblesheetsboolean-string) and then calling [EndExport](EndExport.md)\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public virtual void ExportAllVisibleSheets(String fileName, Boolean resetPageNumberOnEachSheet, String bookmarkName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File where the file will be saved\.|
||**resetPageNumberOnEachSheet**|Boolean|If true, each new sheet will reset the page number shown on Excel headers and footers\.|
||**bookmarkName**|String|If not null, each sheet will be added as an entry on the Bookmarks in the pdf file, under the name specified here\.<br />If you want the Bookmark window to be visible when you open the pdf file, set [PdfWriter.PageLayout](../../FlexCel.Pdf/PdfWriter/PageLayout.md) = [TPageLayout](../../FlexCel.Pdf/TPageLayout.md)  Also, use the [GetBookmarkInformation](GetBookmarkInformation.md) event to further customize what goes in each of the entries\.<br />|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

