---
uid: Printing_and_Exporting-VB.Net_/_Desktop
description: Printing_and_Exporting-VB.Net_/_Desktop
---


# Printing, previewing and exporting files (VB.Net / Desktop)

## Overview


FlexCel reporting is oriented to creating files, not to print them. Once you have the files you can
save them, email them or just print them if that's what you really need. But, sometimes you
might want to directly print the report, and here is where
[FlexCelPrintDocument](~/api/FlexCel.Render/FlexCelPrintDocument/index.md) can be helpful. You might want also to export
the report to PDF, and then you would use [FlexCelPdfExport](~/api/FlexCel.Render/FlexCelPdfExport/index.md). Or you might want to export
the Excel file as an image, or to fax it, using [FlexCelImgExport](~/api/FlexCel.Render/FlexCelImgExport/index.md).

All of those components share a common rendering engine, that
\"renders\" the xls file to a canvas, so it can be printed or saved.
Keep in mind that results are not 100% the same, and they cannot be, but
they are very similar.

[FlexCelPrintDocument](~/api/FlexCel.Render/FlexCelPrintDocument/index.md) is a [Winforms PrintDocument](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.printing.printdocument) descendant, and you can use it on the same way. This means you can use it
with a standard [PrintPreviewDialog](https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.printpreviewdialog) or [PrintPreviewControl](https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.printpreviewcontrol) as you
would do with any [PrintDocument](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.printing.printdocument).

## In this section
* [Printing, previewing and exporting](print-preview-and-export/index.md)

* [Custom previewing](custompreview/index.md)

* [Exporting Excel files to PDF](exportpdf/index.md)

* [Exporting to PDF/A](pdfa/index.md)

* [Signing PDFs](signing-pdfs/index.md)

* [Exporting Excel files to HTML](export-html/index.md)

* [Exporting Excel files to SVG](export-svg/index.md)

* [Rendering standalone objects](render-objects/index.md)

* [Using the FlexCel ASP viewer component](aspnet-html-viewer/index.md)

