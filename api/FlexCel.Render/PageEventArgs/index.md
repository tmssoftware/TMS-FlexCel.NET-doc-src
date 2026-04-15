---
uid: PageEventArgs
description: PageEventArgs
---

# PageEventArgs Class

Arguments passed on [FlexCelPdfExport.BeforeGeneratePage](../FlexCelPdfExport/BeforeGeneratePage.md),  [FlexCelPdfExport.BeforeNewPage](../FlexCelPdfExport/BeforeNewPage.md) and [FlexCelPdfExport.AfterGeneratePage](../FlexCelPdfExport/AfterGeneratePage.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public class PageEventArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[PageEventArgs](PageEventArgs.md)|Creates a new Argument\.<br />|


## Properties

|Name|Description|
|---|---|
|[CurrentPage](CurrentPage.md)|Page currently printing\.<br />|
|[CurrentPageInSheet](CurrentPageInSheet.md)|Page currently printing on the sheet printing\.<br />|
|[CurrentSheet](CurrentSheet.md)|Sheet that is currently being printed\.<br />|
|[File](File.md)|The file with the pdf data\.<br />|
|[PdfExport](PdfExport.md)|The FlexCelPdfExport component doing the export\.<br />|
|[Workbook](Workbook.md)|ExcelFile we are exporting\. Note that this might be a light clone of the workbook assigned to the FlexCelPdfExport component, so it might be different\.<br />|


