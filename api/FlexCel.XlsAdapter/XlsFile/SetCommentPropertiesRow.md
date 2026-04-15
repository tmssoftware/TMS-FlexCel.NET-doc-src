---
uid: XlsFile.SetCommentPropertiesRow
description: XlsFile.SetCommentPropertiesRow
---

# XlsFile\.SetCommentPropertiesRow Method

Sets the comment properties at the specified index\.


## Remarks

This method is used together with [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetCommentPropertiesRow(Int32 row, Int32 commentIndex, <a href="../../FlexCel.Core/TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)|
||**commentProperties**|[TImageProperties](../../FlexCel.Core/TImageProperties/index.md)|Comment properties\. This parameter can be a TImageProperties, or the more complete derived class TCommentProperties, if you need to set extra information like the text alignment\.|


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.CommentRowCount](../../FlexCel.Core/ExcelFile/CommentRowCount.md)
* [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)
* [ExcelFile.GetCommentRow](../../FlexCel.Core/ExcelFile/GetCommentRow.md)
* [ExcelFile.GetCommentRowCol](../../FlexCel.Core/ExcelFile/GetCommentRowCol.md)
* [ExcelFile.GetComment](../../FlexCel.Core/ExcelFile/GetComment.md)
* [ExcelFile.SetCommentRow\(Int32, Int32, String, TImageProperties\)](../../FlexCel.Core/ExcelFile/SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [ExcelFile.SetComment\(Int32, Int32, TRichString\)](../../FlexCel.Core/ExcelFile/SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [ExcelFile.GetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/GetCommentPropertiesRow.md)
* [ExcelFile.GetCommentProperties](../../FlexCel.Core/ExcelFile/GetCommentProperties.md)
* [ExcelFile.SetCommentProperties](../../FlexCel.Core/ExcelFile/SetCommentProperties.md)

