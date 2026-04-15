---
uid: FlexCelPdfExport.AttachFile
description: FlexCelPdfExport.AttachFile
---

# FlexCelPdfExport\.AttachFile Method

## Overloads

* [FlexCelPdfExport\.AttachFile\(String, String, String, TPdfAttachmentKind\)](#flexcelpdfexportattachfilestring-string-string-tpdfattachmentkind)
* [FlexCelPdfExport\.AttachFile\(String, String, String, DateTime, TPdfAttachmentKind, TPdfAttachmentDataProviderDelegate\)](#flexcelpdfexportattachfilestring-string-string-datetime-tpdfattachmentkind-tpdfattachmentdataproviderdelegate)

# FlexCelPdfExport\.AttachFile\(String, String, String, TPdfAttachmentKind\)
Attachs a file to the pdf file\. You can attach files at any time while creating the pdf, but the file will be read only when you call [EndExport](EndExport.md)\. The files that are in the list at the moment of calling EndExport are the ones that will be saved, and they contents of the files will be read then\.

You can remove all the attachments in the file by calling [ClearAttachments](ClearAttachments.md)\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void AttachFile(String fileName, String mimeType, String description, <a href="../../FlexCel.Pdf/TPdfAttachmentKind.md">TPdfAttachmentKind</a> attachmentKind)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|Name on disk of the file to attach\. This will also be the name of the file in  the pdf\. If you want to specify a different name in the pdf than the name on disk, use [AttachFile\(String, String, String, DateTime, TPdfAttachmentKind, TPdfAttachmentDataProviderDelegate\)](AttachFile.md#flexcelpdfexportattachfilestring-string-string-datetime-tpdfattachmentkind-tpdfattachmentdataproviderdelegate)|
||**mimeType**|String|Mime type of the file being attached\.<br />You can use [StandardMimeType](../../FlexCel.Core/StandardMimeType/index.md) for predefined types\.<br />Note that while this might be null or Empty for standard pdf files, for PDF/A3 mime type is required\.<br />If you don't know the mime type, you must specify StandardMimeType\.OctectStream\.<br />|
||**description**|String|Description of the file that the pdf reader will show in the attachment pane\.<br />While not required by PDF/A\-3, it is recommended to provide a description for the file\.|
||**attachmentKind**|[TPdfAttachmentKind](../../FlexCel.Pdf/TPdfAttachmentKind.md)|How the attachment relates to the pdf file\. This is required by PDF/A\-3\.|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

# FlexCelPdfExport\.AttachFile\(String, String, String, DateTime, TPdfAttachmentKind, TPdfAttachmentDataProviderDelegate\)
Attachs a file to the pdf file\. You can attach files at any time while creating the pdf, but the file will be read only when you call [EndExport](EndExport.md)\. The files that are in the list at the moment of calling EndExport are the ones that will be saved, and they contents of the files will be read then\.

You can remove all the attachments in the file by calling [ClearAttachments](ClearAttachments.md)\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void AttachFile(String fileName, String mimeType, String description, DateTime modificationTimeLocalTimeZone, <a href="../../FlexCel.Pdf/TPdfAttachmentKind.md">TPdfAttachmentKind</a> attachmentKind, <a href="../../FlexCel.Pdf/TPdfAttachmentDataProviderDelegate.md">TPdfAttachmentDataProviderDelegate</a> dataProvider)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|Name that will be used for the file in the pdf\.|
||**mimeType**|String|Mime type of the file being attached\.<br />You can use [StandardMimeType](../../FlexCel.Core/StandardMimeType/index.md) for predefined types\.<br />Note that while this might be null or Empty for standard pdf files, for PDF/A3 mime type is required\.<br />If you don't know the mime type, you must specify StandardMimeType\.OctectStream\.<br />|
||**description**|String|Description of the file that the pdf reader will show in the attachment pane\.<br />While not required by PDF/A\-3, it is recommended to provide a description for the file\.|
||**modificationTimeLocalTimeZone**|DateTime|Modification date of the attachment file in the local time zone\.<br />Use DateTime\.MinValue to not write a modification date for the file\.|
||**attachmentKind**|[TPdfAttachmentKind](../../FlexCel.Pdf/TPdfAttachmentKind.md)|How the attachment relates to the pdf file\. This is required by PDF/A\-3\.|
||**dataProvider**|[TPdfAttachment&#8203;Data&#8203;Provider&#8203;Delegate](../../FlexCel.Pdf/TPdfAttachmentDataProviderDelegate.md)|This can be a delegate or lambda expression that will load the data for the file when actually embedding it\. This action will be called at the moment of embedding and must provide the data for the file\.|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

