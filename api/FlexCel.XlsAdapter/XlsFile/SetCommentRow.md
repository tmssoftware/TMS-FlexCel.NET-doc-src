---
uid: XlsFile.SetCommentRow
description: XlsFile.SetCommentRow
---

# XlsFile\.SetCommentRow Method

Changes the properties \(text and position of the popup\) for an existing comment at commentIndex\.
To delete a comment, set a "new TRichString\(\)" as the "value" param\. To add a new comment, use [ExcelFile.SetComment\(Int32, Int32, TRichString\)](../../FlexCel.Core/ExcelFile/SetComment.md#excelfilesetcommentint32-int32-trichstring)\.


## Remarks

This method is used together with [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetCommentRow(Int32 row, Int32 commentIndex, <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> value, <a href="../../FlexCel.Core/TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)|
||**value**|[TRichString](../../FlexCel.Core/TRichString/index.md)|Text of the comment\. Set it to "new TRichString\(\)" to remove the comment\.|
||**commentProperties**|[TImageProperties](../../FlexCel.Core/TImageProperties/index.md)|Properties of the popup\.|


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.CommentRowCount](../../FlexCel.Core/ExcelFile/CommentRowCount.md)
* [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)
* [ExcelFile.GetCommentRow](../../FlexCel.Core/ExcelFile/GetCommentRow.md)
* [ExcelFile.GetCommentRowCol](../../FlexCel.Core/ExcelFile/GetCommentRowCol.md)
* [ExcelFile.GetComment](../../FlexCel.Core/ExcelFile/GetComment.md)
* [ExcelFile.SetComment\(Int32, Int32, TRichString\)](../../FlexCel.Core/ExcelFile/SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [ExcelFile.GetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/GetCommentPropertiesRow.md)
* [ExcelFile.SetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/SetCommentPropertiesRow.md)
* [ExcelFile.SetCommentProperties](../../FlexCel.Core/ExcelFile/SetCommentProperties.md)

