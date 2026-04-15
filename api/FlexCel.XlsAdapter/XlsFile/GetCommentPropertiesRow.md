---
uid: XlsFile.GetCommentPropertiesRow
description: XlsFile.GetCommentPropertiesRow
---

# XlsFile\.GetCommentPropertiesRow Method

Returns the comment properties for the popup at position commentIndex

## Remarks

This method is used together with [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TCommentProperties/index.md">TCommentProperties</a> GetCommentPropertiesRow(Int32 row, Int32 commentIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)|


## Returns

The comment properties\.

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
* [ExcelFile.SetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/SetCommentPropertiesRow.md)
* [ExcelFile.SetCommentProperties](../../FlexCel.Core/ExcelFile/SetCommentProperties.md)

