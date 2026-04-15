---
uid: ExcelFile.GetCommentProperties
description: ExcelFile.GetCommentProperties
---

# ExcelFile\.GetCommentProperties Method

Gets the popup placement for an existing comment\. If there is not a comment on cell \(row,col\), this will return null\.


## Remarks

Note that you can change the size but not the placement of the popup\.
This placement you set here is the one you see when you right click the cell and choose "Show comment"\.
The yellow popup box is placed automatically by excel\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TCommentProperties/index.md">TCommentProperties</a> GetCommentProperties(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)\.|
||**col**|Int32|Column index \(1 based\)|


## Returns

Placement of the comment popup\.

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

