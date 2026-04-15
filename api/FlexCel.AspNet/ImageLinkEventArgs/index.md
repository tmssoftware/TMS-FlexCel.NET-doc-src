---
uid: ImageLinkEventArgs
description: ImageLinkEventArgs
---

# ImageLinkEventArgs Class

Arguments passed on [FlexCelAspViewer.ImageLink](../FlexCelAspViewer/ImageLink.md),

## Syntax

**Namespace:** [FlexCel.AspNet](../index.md)

<pre><code class="lang-cs hljs">public class ImageLinkEventArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[ImageLinkEventArgs](ImageLinkEventArgs.md)|Creates a new Argument\.<br />|


## Properties

|Name|Description|
|---|---|
|[AlternateText](AlternateText.md)|Alternate text for the image, to show in the "ALT" tag when a browser can not display images\.<br />By default this is set to the text in the box "Alternative Text" in the web tab on the image properties\.<br />If no Alternative text is supplied in the file, the image name will be used here\.<br />|
|[ImageLink](ImageLink.md)|The link that will be inserted in the html file\. Modify it to create your won link to the HttpHandler\.<br />|
|[ObjectIndex](ObjectIndex.md)|Object index of the object being rendered\. You can use xls\.&#8203;Get&#8203;Object\(&#8203;object&#8203;Index\) to get the object properties\.<br />If the image is not an object \(for example it is a rotated text\) this property will be \-1\.<br />|
|[SavedImageFormat](SavedImageFormat.md)|File format in which the image is\.<br />|
|[ShapeProps](ShapeProps.md)|Shape properties of the object being rendered\. You can use them to get the name of the object, its size, etc\.<br />If the image is not an object \(for example it is a rotated text\) this property will be null\.<br />|
|[Workbook](Workbook.md)|ExcelFile with the image, positioned in the sheet that we are rendering\.<br />Make sure if you modify ActiveSheet of this instance to restore it back to the original value before exiting the event\.<br />|


