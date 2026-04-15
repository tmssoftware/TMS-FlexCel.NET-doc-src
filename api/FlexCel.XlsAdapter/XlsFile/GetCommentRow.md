---
uid: XlsFile.GetCommentRow
description: XlsFile.GetCommentRow
---

# XlsFile\.GetCommentRow Method

Returns the comment at position commentIndex on the specified row\.


## Remarks

This method is used together with [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> GetCommentRow(Int32 row, Int32 commentIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)\. See [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)|


## Returns

Comment at the specified position\.

## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.CommentRowCount](../../FlexCel.Core/ExcelFile/CommentRowCount.md)
* [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)
* [ExcelFile.GetCommentRowCol](../../FlexCel.Core/ExcelFile/GetCommentRowCol.md)
* [ExcelFile.GetComment](../../FlexCel.Core/ExcelFile/GetComment.md)
* [ExcelFile.SetCommentRow\(Int32, Int32, String, TImageProperties\)](../../FlexCel.Core/ExcelFile/SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [ExcelFile.SetComment\(Int32, Int32, TRichString\)](../../FlexCel.Core/ExcelFile/SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [ExcelFile.GetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/GetCommentPropertiesRow.md)
* [ExcelFile.SetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/SetCommentPropertiesRow.md)
* [ExcelFile.SetCommentProperties](../../FlexCel.Core/ExcelFile/SetCommentProperties.md)

