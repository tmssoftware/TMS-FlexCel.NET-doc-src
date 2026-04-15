---
uid: ExcelFile.SetCommentProperties
description: ExcelFile.SetCommentProperties
---

# ExcelFile\.SetCommentProperties Method

Sets the popup placement for an existing comment\. If there is not a comment on cell \(row,col\), this will create an empty one\.


## Remarks

Note that you can change the size but not the placement of the popup\.
This placement you set here is the one you see when you right click the cell and choose "Show comment"\.
The yellow popup box is placed automatically by excel\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCommentProperties(Int32 row, Int32 col, <a href="../TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**col**|Int32|Column index \(1 based\)|
||**commentProperties**|[TImageProperties](../TImageProperties/index.md)|Placement and properties of the comment popup\. Null if there is no comment on the cell\. This parameter can be a TImageProperties, or the more complete derived class TCommentProperties, if you need to set extra information like the text alignment\.|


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
* [GetCommentProperties](GetCommentProperties.md)
* [SetCommentPropertiesRow](SetCommentPropertiesRow.md)

