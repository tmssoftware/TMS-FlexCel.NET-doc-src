---
uid: FlexCelAspViewer
description: FlexCelAspViewer
---

# FlexCelAspViewer Class

An ASP\.NET component that can be used to embed an Excel file as HTML in a WebForm\.


## Syntax

**Namespace:** [FlexCel.AspNet](../index.md)

<pre><code class="lang-cs hljs">public class FlexCelAspViewer: WebControl</code></pre>

## Constructors

|Name|Description|
|---|---|
|[FlexCelAspViewer](FlexCelAspViewer.md)|Creates a new instance of FlexCelAspViewer\.<br />|


## Methods

|Name|Description|
|---|---|
|[OnImageLink](OnImageLink.md)|Replace this event when creating a custom descendant of FlexCelAspViewer\.<br />|
|[OnNamedRangeExport](OnNamedRangeExport.md)|Replace this event when creating a custom descendant of FlexCelAspViewer\.<br />|
|[OnPreRender](OnPreRender.md)|This prerender method is overriden so it saves the CSS rules to the head part of the html file\.<br />|
|[OnSaveImage](OnSaveImage.md)|Replace this event when creating a custom descendant of FlexCelAspViewer\.<br />|
|[RenderContents](RenderContents.md)|Method overriden to return the exported xls file as HTML\.<br />|


## Properties

|Name|Description|
|---|---|
|[HtmlExport](HtmlExport.md)|Component that will do the actual conversion from an Excel file to HTML\. Most of the export settings should be changed in this component\.<br />|
|[ImageExportMode](ImageExportMode.md)|How the images will be served to the browser\. See t['Creating a file using flexcelaspviewer component' in the Html Exporting Guide](xref:HtmlExportingGuide#creating-a-file-using-flexcelaspviewer-component) for more information\.<br />|
|[ImageHandlerName](ImageHandlerName.md)|Name for the ImageHandler used to return images when [ImageExportMode](ImageExportMode.md) is not [TImageExport&#8203;Mode.&#8203;Temporary&#8203;Files](../TImageExportMode.md)\.<br />You need to add this name in web\.config in your app\.<br />|
|[ImageParameterName](ImageParameterName.md)|Name for the parameter used to return the image in the URL\. name when [ImageExportMode](ImageExportMode.md) is [TImageExport&#8203;Mode.&#8203;Unique&#8203;Temporary&#8203;Files](../TImageExportMode.md)\.<br />This parameter will appear in the url as: http:&#8203;//&#8203;server/&#8203;\.&#8203;\.&#8203;\.&#8203;/flexcelviewer\.&#8203;ashx?&#8203;IMAGEPARAMETERNAME=&#8203;Imagename|
|[ImageTimeout](ImageTimeout.md)|Time in minutes that temporary images will live in the server before being deleted\.<br />Temporary images older than "current date \- imageTimeOut" will be removed each time a new call to this component is made\.<br />Set this property to 0 or a negative value to not delete any image, if you wish to do the cleanup yourself using a server script\.<br />See also [MaxTemporaryImages](MaxTemporaryImages.md)|
|[MaxTemporaryImages](MaxTemporaryImages.md)|Maximum number of temporary images in the images folder\. Set it to 0 or a negative value if you want unlimited images\.<br />Use this variable to avoid Denial of Service conditions\. For example, a malicious user could keep continuously refreshing the webpage, without waiting for the page to load\. As all images are created each time he refreshes, but they are never deleted \(because they are never requested back\) the disk could fill very fast, not giving time to the [ImageTimeout](ImageTimeout.md)[...[more]](MaxTemporaryImages.md)|
|[RelativeImagePath](RelativeImagePath.md)|Path where the images will be stored, relative to the path where the page is in\.<br />Try to use a different folder for the images, so it is easier to delete them later\.<br />|
|[SheetExport](SheetExport.md)|Defines how many sheets will be exported\.<br />|
|[SheetSeparator](SheetSeparator.md)|Defines a separator between multiple sheets when exporting all visible sheets\. You can use for example \<hr> here to write an horizontal ruler between sheets\.<br />|


## Events

|Name|Description|
|---|---|
|[ImageLink](ImageLink.md)|Use this event to customize the links in the HTML file when using [TImageExport&#8203;Mode.&#8203;Custom&#8203;Storage](../TImageExportMode.md)\.<br />|
|[NamedRangeExport](NamedRangeExport.md)|Use this event to customize how a named range if exported to the HTML file\. Note that for this event to be called, you first need to set [HtmlExport](HtmlExport.md)\.ExportNamedRanges = true\. If you want to change the id that will be exported or exclude certain named from being exported, you can do so here\.<br />|
|[SaveImage](SaveImage.md)|Use this event to save the images into other place\. You will normally need to use this event when implementing your own Http Handler to return the images\.<br />|


