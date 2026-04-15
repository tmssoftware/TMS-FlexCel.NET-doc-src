---
uid: FlexCel.Render
description: FlexCel.Render
---

# FlexCel.Render Namespace

Classes related to rendering an Excel sheet so you can display it on the screen, print it or export it to other file formats\.

## Classes

|Name|Description|
|---|---|
|[FlexCelHtmlExport](FlexCelHtmlExport/index.md)|A component for exporting an Excel file to HTML\.<br />|
|[FlexCelHtmlExport&#8203;Progress](FlexCelHtmlExportProgress/index.md)|Indicates how much of the report has been generated\.<br />|
|[FlexCelImgExport](FlexCelImgExport/index.md)|A component for exporting an Excel file to an image\. It can return an image object, or the actual bytes of a specific file format\. \(like gif, tiff or png\)|
|[FlexCelPdfExport](FlexCelPdfExport/index.md)|A component for exporting an Excel file to PDF\.<br />|
|[FlexCelPdfExport&#8203;Progress](FlexCelPdfExportProgress/index.md)|Indicates how much of the report has been generated\.<br />|
|[FlexCelPrintDocument](FlexCelPrintDocument/index.md)|A PrintDocument descendant that can be used to print and preview an Excel document\.<br />|
|[FlexCelSVGExport](FlexCelSVGExport/index.md)|A component for exporting an Excel file to an SVG \(Scalable Vector Graphics\) image\.<br />|
|[GetBookmarkInformation&#8203;Args](GetBookmarkInformationArgs/index.md)|Arguments passed on [FlexCelPdfExport.&#8203;Get&#8203;Bookmark&#8203;Information](FlexCelPdfExport/GetBookmarkInformation.md),|
|[ImageInformation&#8203;Event&#8203;Args](ImageInformationEventArgs/index.md)|Arguments passed on [FlexCelHtmlExport.&#8203;OnGet&#8203;Image&#8203;Information](FlexCelHtmlExport/OnGetImageInformation.md),|
|[ImgPaintEventArgs](ImgPaintEventArgs/index.md)|Arguments passed on Paint events\.<br />|
|[NamedRangeExport&#8203;Event&#8203;Args](NamedRangeExportEventArgs/index.md)|Arguments passed on [FlexCelHtmlExport.&#8203;OnNamed&#8203;Range&#8203;Export](FlexCelHtmlExport/OnNamedRangeExport.md),|
|[PageEventArgs](PageEventArgs/index.md)|Arguments passed on [FlexCelPdfExport.&#8203;Before&#8203;Generate&#8203;Page](FlexCelPdfExport/BeforeGeneratePage.md),  [FlexCelPdfExport.&#8203;Before&#8203;NewPage](FlexCelPdfExport/BeforeNewPage.md) and [FlexCelPdfExport.&#8203;After&#8203;Generate&#8203;Page](FlexCelPdfExport/AfterGeneratePage.md)|
|[PrintHardMargins&#8203;Event&#8203;Args](PrintHardMarginsEventArgs/index.md)|Arguments passed on [FlexCelPrint&#8203;Document.&#8203;Get&#8203;Printer&#8203;Hard&#8203;Margins](FlexCelPrintDocument/GetPrinterHardMargins.md)\.<br />|
|[SaveImageEventArgs](SaveImageEventArgs/index.md)|Arguments passed on [FlexCelHtmlExport.&#8203;OnSave&#8203;Image](FlexCelHtmlExport/OnSaveImage.md),|
|[SheetSelector&#8203;Entry&#8203;Event&#8203;Args](SheetSelectorEntryEventArgs/index.md)|Arguments passed on FlexCel\.&#8203;Render\.&#8203;TStandard&#8203;Sheet&#8203;Selector\.&#8203;OnSheet&#8203;Selector&#8203;Entry\.<br />|
|[SVGExportParameters](SVGExportParameters/index.md)|Parameters used when exporting to SVG\.<br />|
|[TCssInformation](TCssInformation/index.md)|Encapsulates the information needed to create external CSS files\.<br />Note that if you use the same TCssInformation instance to create different html files, the CSS file created will be only one\.<br />|
|[TGeneratedFiles](TGeneratedFiles/index.md)|An object containing all the files generated in the export\.<br />|
|[THtmlExtraInfo](THtmlExtraInfo/index.md)|Stores extra data to write in the HTML file\.<br />|
|[THtmlHotTrack](THtmlHotTrack/index.md)|Defines how and if the cells will be highlighted when the mouse is over them\.<br />|
|[THtmlSpreadView](THtmlSpreadView/index.md)|The properties in this class make the generated file look more like when you view a Spreadsheet in Excel, and less like a printed page\. By default, FlexCel tries to mimic the printed\-page output, not the interactive view\.<br />|
|[TImgExportInfo](TImgExportInfo/index.md)|Holds information needed to export the pages, so it is only calculated once\.<br />|
|[TOneImgExportInfo](TOneImgExportInfo/index.md)|Holds information needed to export one of the workbook sheets, so it is only calculated once\.<br />|
|[TPartialExportState](TPartialExportState/index.md)|This class is used to save the necessary information to partially export a file\.<br />|
|[TSheetSelector](TSheetSelector/index.md)|Abstract class to implement a Sheet Selector\. Derive from this class for example to implement tabs with images\. For a standard implementation using CSS Tabs and divs, use [TStandardSheet&#8203;Selector](TStandardSheetSelector/index.md)|
|[TSheetSelectorLink](TSheetSelectorLink/index.md)|Holds the sheet name in Excel and in the file\.<br />|
|[TStandardSheet&#8203;Selector](TStandardSheetSelector/index.md)|Implements a standard sheet selector \(with CSS tabs\) that will allow you to change the page when exporting multiple sheets\.<br />You can customize its default behavior by altering the CSS properties, or by inheriting from it and replacing the virtual methods\.<br />If you want to create a completely new type of sheet selector, derive it from [TSheetSelector](TSheetSelector/index.md) instead of this class\.<br />|
|[TStandardSheet&#8203;Selector&#8203;Styles](TStandardSheetSelectorStyles/index.md)|Holds the styles for one of the positions of a [TStandardSheet&#8203;Selector](TStandardSheetSelector/index.md)\.<br />|


## Structures

|Name|Description|
|---|---|
|[TLightImgExportInfo](TLightImgExportInfo/index.md)|A class with only the specific data needed, so it can be stored in a cache\.<br />|


## Enumerations

|Name|Description|
|---|---|
|[THtmlImageFormat](THtmlImageFormat.md)|Possible values in which we can save an image when exporting to HTML\.<br />|
|[TSheetSelector&#8203;Position](TSheetSelectorPosition.md)|Where to place the tabs for selecting a sheet when exporting multiple sheets\.<br />You might combine more than one, for example, to have tabs at the top and bottom: C\#: TSheetSelector&#8203;Position\.&#8203;Top \| TSheetSelector&#8203;Position\.&#8203;Bottom VB\.NET, Delphi\.NET: TSheetSelector&#8203;Position\.&#8203;Top or TSheetSelector&#8203;Position\.&#8203;Bottom|


## Delegates

|Name|Description|
|---|---|
|[GetBookmarkInformation&#8203;Event&#8203;Handler](GetBookmarkInformationEventHandler.md)|This event will happen each time a PDF bookmark is automatically added by FlexCel\. You can use it to customize the bookmark, for example change the font color or style\.<br />|
|[ImageInformation&#8203;Event&#8203;Handler](ImageInformationEventHandler.md)|Delegate used to specify where to store the images on a page\.<br />|
|[NamedRangeExport&#8203;Event&#8203;Handler](NamedRangeExportEventHandler.md)|Delegate used to customize exporting of named ranges on a page\.<br />|
|[PageEventHandler](PageEventHandler.md)|Generic delegate for After/Before page events\.<br />|
|[PaintEventHandler](PaintEventHandler.md)|Delegate for Paint events\.<br />|
|[PrintHardMargins&#8203;Event&#8203;Handler](PrintHardMarginsEventHandler.md)|Delegate for getting the printer physical margins\.<br />|
|[SaveImageEvent&#8203;Handler](SaveImageEventHandler.md)|Delegate used to specify where to store the images on a page\.<br />|
|[SheetSelector&#8203;Entry&#8203;Event&#8203;Handler](SheetSelectorEntryEventHandler.md)|Delegate used to specify how the Sheet Selector will be like\.<br />|


