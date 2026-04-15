---
uid: ExcelFile.SetCommentRow
description: ExcelFile.SetCommentRow
---

# ExcelFile\.SetCommentRow Method

## Overloads

* [ExcelFile\.SetCommentRow\(Int32, Int32, TRichString, TImageProperties\)](#excelfilesetcommentrowint32-int32-trichstring-timageproperties)
* [ExcelFile\.SetCommentRow\(Int32, Int32, String, TImageProperties\)](#excelfilesetcommentrowint32-int32-string-timageproperties)

# ExcelFile\.SetCommentRow\(Int32, Int32, TRichString, TImageProperties\)
Changes the properties \(text and position of the popup\) for an existing comment at commentIndex\.
To delete a comment, set a "new TRichString\(\)" as the "value" param\. To add a new comment, use [SetComment\(Int32, Int32, TRichString\)](SetComment.md#excelfilesetcommentint32-int32-trichstring)\.


## Remarks

This method is used together with [CommentCountRow](CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCommentRow(Int32 row, Int32 commentIndex, <a href="../TRichString/index.md">TRichString</a> value, <a href="../TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Text of the comment\. Set it to "new TRichString\(\)" to remove the comment\.|
||**commentProperties**|[TImageProperties](../TImageProperties/index.md)|Properties of the popup\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRow](GetCommentRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetComment\(Int32, Int32, TRichString\)](SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

# ExcelFile\.SetCommentRow\(Int32, Int32, String, TImageProperties\)
Changes the properties \(text and position of the popup\) for an existing comment at commentIndex\.
To delete a comment, set a String\.Empty as the "value" param\. To add a new comment, use [SetComment\(Int32, Int32, TRichString\)](SetComment.md#excelfilesetcommentint32-int32-trichstring)\.


## Remarks

This method is used together with [CommentCountRow](CommentCountRow.md)\. See the reference on it for an example\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCommentRow(Int32 row, Int32 commentIndex, String value, <a href="../TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**commentIndex**|Int32|Comment index \(1 based\)|
||**value**|String|Text of the comment\. Set it to String\.Empty to remove the comment\.|
||**commentProperties**|[TImageProperties](../TImageProperties/index.md)|Properties of the popup\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRow](GetCommentRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetComment\(Int32, Int32, TRichString\)](SetComment.md#excelfilesetcommentint32-int32-trichstring)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

