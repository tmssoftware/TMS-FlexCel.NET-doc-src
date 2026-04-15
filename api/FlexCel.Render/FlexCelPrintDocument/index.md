---
uid: FlexCelPrintDocument
description: FlexCelPrintDocument
---

# FlexCelPrintDocument Class

A PrintDocument descendant that can be used to print and preview an Excel document\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public class FlexCelPrintDocument: PrintDocument</code></pre>

## Constructors

|Name|Description|
|---|---|
|[FlexCelPrintDocument](FlexCelPrintDocument.md)|**Overloaded<br />**  [FlexCelPrintDocument](FlexCelPrintDocument.md#flexcelprintdocumentflexcelprintdocument)<br />  [FlexCelPrintDocument\(ExcelFile\)](FlexCelPrintDocument.md#flexcelprintdocumentflexcelprintdocumentexcelfile)<br />|


## Methods

|Name|Description|
|---|---|
|[OnBeforePrintPage](OnBeforePrintPage.md)|Replace this event when creating a custom descendant of FlexCelPrint&#8203;Document\.&#8203;<br />|
|[OnBeginPrint](OnBeginPrint.md)|Raises the BeginPrint event\. It is called after the Print method is called and before the first page of the document prints\.<br />|
|[OnEndPrint](OnEndPrint.md)|Raises the EndPrint event\. It is called after the Print method has finished\.<br />|
|[OnGetPrinter&#8203;Hard&#8203;Margins](OnGetPrinterHardMargins.md)|Replace this event when creating a custom descendant of FlexCelPrint&#8203;Document\.&#8203;<br />|
|[OnPrintPage](OnPrintPage.md)|Raises the **PrintDocument\.&#8203;Print&#8203;Page** event\. It is called before a page prints\.<br />|
|[OnQueryPageSettings](OnQueryPageSettings.md)|Overrides the standard method to change landscape or portrait settings when [AllVisibleSheets](AllVisibleSheets.md) is true\. You can override this method  on a descendant class to change the behavior\./>|


## Properties

|Name|Description|
|---|---|
|[AllVisibleSheets](AllVisibleSheets.md)|If true, All visible sheets on the workbook will be printed\. See [ResetPageNumber&#8203;OnEach&#8203;Sheet](ResetPageNumberOnEachSheet.md) for behavior of the page number when printing multiple sheets\.<br />|
|[AntiAliasedText](AntiAliasedText.md)|When true, the text will be antialiased\. Depending on the device display might look better, but it consumes more processor time\.<br />|
|[CurrentPage](CurrentPage.md)|Returns the next page that we are going to print\.<br />|
|[CurrentPageInSheet](CurrentPageInSheet.md)|Returns the next page we are going to print, on the current sheet\.<br />When not printing more than one sheet, it is equivalent to [CurrentPage](CurrentPage.md)|
|[ExportSheetBackground&#8203;Images](ExportSheetBackgroundImages.md)|If false \(the default\) then the background images in the sheet won't be printed\. Note that Excel doesn't print background images, and when it shows them on the screen they look the same no matter the sheet zoom\.<br />When you set this to true we will try to print the image, but it will grow and shrink when you zoom, making it look different from what Excel shows\.<br />|
|[HidePrintObjects](HidePrintObjects.md)|Select which kind of objects should not be printed or exported to pdf\.<br />|
|[PrintRangeBottom](PrintRangeBottom.md)|Last row to print \(1 based\)\. if this or any other PrintRange property is 0, the range will be automatically calculated\.<br />|
|[PrintRangeLeft](PrintRangeLeft.md)|First column to print \(1 based\)\. if this or any other PrintRange property is 0, the range will be automatically calculated\.<br />|
|[PrintRangeRight](PrintRangeRight.md)|Last column to print \(1 based\)\. if this or any other PrintRange property is 0, the range will be automatically calculated\.<br />|
|[PrintRangeTop](PrintRangeTop.md)|First row to print \(1 based\)\. if this or any other PrintRange property is 0, the range will be automatically calculated\.<br />|
|[ResetPageNumber&#8203;OnEach&#8203;Sheet](ResetPageNumberOnEachSheet.md)|This property only makes sense when [AllVisibleSheets](AllVisibleSheets.md) is true\. On that case, if this property is true each sheet of the workbook will have the page number reset\. For example if the xls file has 2 sheets and each has 3 pages:  When ResetPageNumber&#8203;OnEach&#8203;Sheet = true then footers will look like "Page 1 of 3"\. If false, they will look like "Page 5 of 6"|
|[Workbook](Workbook.md)|The ExcelFile to print\.<br />|


## Events

|Name|Description|
|---|---|
|[BeforePrintPage](BeforePrintPage.md)|Fires before printing each sheet, so you can print and set up your own stuff before FlexCel renders the page\.<br />|
|[GetPrinterHard&#8203;Margins](GetPrinterHardMargins.md)|On \.NET there is no way to get the actual physical margins of a printer without a p/invoke\.<br />As FlexCel doesn't contain p/invokes \(in order to be portable to any platform\), it will try to guess the best value for them by averaging the printer visible clip area\. If you are not getting good results, you can let FlexCel know the real printer margins on this event\. Normally, you would call GetDeviceCaps for this\.<br />|


