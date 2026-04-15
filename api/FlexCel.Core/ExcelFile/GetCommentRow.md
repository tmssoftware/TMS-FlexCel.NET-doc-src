---
uid: ExcelFile.GetCommentRow
description: ExcelFile.GetCommentRow
---

# ExcelFile\.GetCommentRow Method

Returns the comment at position commentIndex on the specified row\.


## Remarks

This method is used together with [CommentCountRow](CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TRichString/index.md">TRichString</a> GetCommentRow(Int32 row, Int32 commentIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)\. See [CommentCountRow](CommentCountRow.md)|


## Returns

Comment at the specified position\.

## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetCommentRow\(Int32, Int32, String, TImageProperties\)](SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [SetComment\(Int32, Int32, TRichString\)](SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

