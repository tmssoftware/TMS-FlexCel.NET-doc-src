---
uid: XlsFile.GetCommentRowCol
description: XlsFile.GetCommentRowCol
---

# XlsFile\.GetCommentRowCol Method

Returns the column for comment at position commentIndex

## Remarks

This method is used together with [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetCommentRowCol(Int32 row, Int32 commentIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row with the comment\. \(1 based\)|
||**commentIndex**|Int32|Index of the comment \(1 based\)|


## Returns

The column index corresponding to the comment\.

## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.CommentRowCount](../../FlexCel.Core/ExcelFile/CommentRowCount.md)
* [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)
* [ExcelFile.GetCommentRow](../../FlexCel.Core/ExcelFile/GetCommentRow.md)
* [ExcelFile.GetComment](../../FlexCel.Core/ExcelFile/GetComment.md)
* [ExcelFile.SetCommentRow\(Int32, Int32, String, TImageProperties\)](../../FlexCel.Core/ExcelFile/SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [ExcelFile.SetComment\(Int32, Int32, TRichString\)](../../FlexCel.Core/ExcelFile/SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [ExcelFile.GetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/GetCommentPropertiesRow.md)
* [ExcelFile.SetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/SetCommentPropertiesRow.md)
* [ExcelFile.SetCommentProperties](../../FlexCel.Core/ExcelFile/SetCommentProperties.md)

