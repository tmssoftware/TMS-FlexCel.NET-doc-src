---
uid: XlsFile.GetComment
description: XlsFile.GetComment
---

# XlsFile\.GetComment Method

Returns the comment at the specified row and column, or an empty string if there is no comment on that cell\.


## Remarks

Use this method when you are searching for a comment on a fixed position\. To loop along all comments on a sheet, see [ExcelFile.CommentRowCount](../../FlexCel.Core/ExcelFile/CommentRowCount.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> GetComment(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**col**|Int32|Column index \(1 based\)|


## Returns

The comment on the specified cell, String\.Empty if there is no comment on it\.

## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.CommentRowCount](../../FlexCel.Core/ExcelFile/CommentRowCount.md)
* [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)
* [ExcelFile.GetCommentRow](../../FlexCel.Core/ExcelFile/GetCommentRow.md)
* [ExcelFile.GetCommentRowCol](../../FlexCel.Core/ExcelFile/GetCommentRowCol.md)
* [ExcelFile.SetCommentRow\(Int32, Int32, String, TImageProperties\)](../../FlexCel.Core/ExcelFile/SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [ExcelFile.SetComment\(Int32, Int32, TRichString\)](../../FlexCel.Core/ExcelFile/SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [ExcelFile.GetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/GetCommentPropertiesRow.md)
* [ExcelFile.SetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/SetCommentPropertiesRow.md)
* [ExcelFile.SetCommentProperties](../../FlexCel.Core/ExcelFile/SetCommentProperties.md)

