---
uid: ExcelFile.SetComment
description: ExcelFile.SetComment
---

# ExcelFile\.SetComment Method

## Overloads

* [ExcelFile\.SetComment\(Int32, Int32, String\)](#excelfilesetcommentint32-int32-string)
* [ExcelFile\.SetComment\(Int32, Int32, TRichString\)](#excelfilesetcommentint32-int32-trichstring)
* [ExcelFile\.SetComment\(Int32, Int32, TRichString, String, TImageProperties\)](#excelfilesetcommentint32-int32-trichstring-string-timageproperties)
* [ExcelFile\.SetComment\(Int32, Int32, String, String, TImageProperties\)](#excelfilesetcommentint32-int32-string-string-timageproperties)

# ExcelFile\.SetComment\(Int32, Int32, String\)
Sets or deletes a comment at the specified cell\.


## Remarks

To delete a comment, set its value to String\.Empty\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetComment(Int32 row, Int32 col, String value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**col**|Int32|Column index \(1 based\)|
||**value**|String|Text of the comment\. Set it to String\.Empty to delete the comment\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRow](GetCommentRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetCommentRow\(Int32, Int32, String, TImageProperties\)](SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

# ExcelFile\.SetComment\(Int32, Int32, TRichString\)
Sets or deletes a comment at the specified cell\.


## Remarks

To delete a comment, set its value to String\.Empty\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetComment(Int32 row, Int32 col, <a href="../TRichString/index.md">TRichString</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**col**|Int32|Column index \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Text of the comment\. Set it to String\.Empty to delete the comment\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRow](GetCommentRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetCommentRow\(Int32, Int32, String, TImageProperties\)](SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

# ExcelFile\.SetComment\(Int32, Int32, TRichString, String, TImageProperties\)
Sets or deletes a comment at the specified cell\.


## Remarks

To delete a comment, set its value to String\.Empty\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetComment(Int32 row, Int32 col, <a href="../TRichString/index.md">TRichString</a> value, String author, <a href="../TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**col**|Int32|Column index \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Text of the comment\. Set it to String\.Empty to delete the comment\.|
||**author**|String|Author of the comment\.|
||**commentProperties**|[TImageProperties](../TImageProperties/index.md)|Properties of the popup\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRow](GetCommentRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetCommentRow\(Int32, Int32, String, TImageProperties\)](SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

# ExcelFile\.SetComment\(Int32, Int32, String, String, TImageProperties\)
Sets or deletes a comment at the specified cell\.


## Remarks

To delete a comment, set its value to String\.Empty\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetComment(Int32 row, Int32 col, String value, String author, <a href="../TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**col**|Int32|Column index \(1 based\)|
||**value**|String|Text of the comment\. Set it to String\.Empty to delete the comment\.|
||**author**|String|Author of the comment\.|
||**commentProperties**|[TImageProperties](../TImageProperties/index.md)|Properties of the popup\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [CommentRowCount](CommentRowCount.md)
* [CommentCountRow](CommentCountRow.md)
* [GetCommentRow](GetCommentRow.md)
* [GetCommentRowCol](GetCommentRowCol.md)
* [GetComment](GetComment.md)
* [SetCommentRow\(Int32, Int32, String, TImageProperties\)](SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [GetCommentPropertiesRow](GetCommentPropertiesRow.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)
* [SetCommentProperties](SetCommentProperties.md)

