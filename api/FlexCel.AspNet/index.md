---
uid: FlexCel.AspNet
description: FlexCel.AspNet
---

# FlexCel.AspNet Namespace

Classes for using FlexCel directly in ASP\.NET as WebForms components\.

## Classes

|Name|Description|
|---|---|
|[FlexCelAspExport](FlexCelAspExport/index.md)|A FlexCelHtmlExport specialized to export pages with FlexCelAspViewer\.<br />This class is mainly for internal use, there is no need to use it directly\.<br />|
|[FlexCelAspViewer](FlexCelAspViewer/index.md)|An ASP\.NET component that can be used to embed an Excel file as HTML in a WebForm\.<br />|
|[FlexCelHtmlImage&#8203;Handler](FlexCelHtmlImageHandler/index.md)|This is a base image handler you can use to create your own\.<br />This code is adapted from here: http:&#8203;//&#8203;www\.&#8203;hanselman\.&#8203;com/&#8203;blog/&#8203;Perma&#8203;Link,&#8203;guid,&#8203;5c59d662\-&#8203;b250\-&#8203;4eb2\-&#8203;96e4\-&#8203;f274295bd52e\.&#8203;aspx We would like to thank Scott Hanselman for the  insightful article\.<br />|
|[ImageLinkEventArgs](ImageLinkEventArgs/index.md)|Arguments passed on [FlexCelAspViewer.&#8203;Image&#8203;Link](FlexCelAspViewer/ImageLink.md),|
|[UniqueTemporary&#8203;Files&#8203;Image&#8203;Handler](UniqueTemporaryFilesImageHandler/index.md)|The image handler used when you select [TImageExport&#8203;Mode.&#8203;Unique&#8203;Temporary&#8203;Files](TImageExportMode.md)|


## Enumerations

|Name|Description|
|---|---|
|[THtmlSheetExport](THtmlSheetExport.md)|Defines how many sheets will be exported\.<br />|
|[TImageExportMode](TImageExportMode.md)|How images on the Excel file will be stored in order to be served to the browser\.<br />|


## Delegates

|Name|Description|
|---|---|
|[ImageLinkEvent&#8203;Handler](ImageLinkEventHandler.md)|Delegate used to specify where to store the images on a page\.<br />|


