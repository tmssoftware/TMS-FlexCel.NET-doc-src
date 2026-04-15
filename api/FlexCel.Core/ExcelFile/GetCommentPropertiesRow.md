---
uid: ExcelFile.GetCommentPropertiesRow
description: ExcelFile.GetCommentPropertiesRow
---

# ExcelFile\.GetCommentPropertiesRow Method

Returns the comment properties for the popup at position commentIndex

## Remarks

This method is used together with [CommentCountRow](CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TCommentProperties/index.md">TCommentProperties</a> GetCommentPropertiesRow(Int32 row, Int32 commentIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)|


## Returns

The comment properties\.

## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRow](GetCommentRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetCommentRow\(Int32, Int32, String, TImageProperties\)](SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [SetComment\(Int32, Int32, TRichString\)](SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

