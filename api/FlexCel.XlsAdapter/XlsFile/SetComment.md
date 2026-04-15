---
uid: XlsFile.SetComment
description: XlsFile.SetComment
---

# XlsFile\.SetComment Method

Sets or deletes a comment at the specified cell\.


## Remarks

To delete a comment, set its value to String\.Empty\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetComment(Int32 row, Int32 col, <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> value, String author, <a href="../../FlexCel.Core/TImageProperties/index.md">TImageProperties</a> commentProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1 based\)|
||**col**|Int32|Column index \(1 based\)|
||**value**|[TRichString](../../FlexCel.Core/TRichString/index.md)|Text of the comment\. Set it to String\.Empty to delete the comment\.|
||**author**|String|Author of the comment\.|
||**commentProperties**|[TImageProperties](../../FlexCel.Core/TImageProperties/index.md)|Properties of the popup\.|


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.CommentRowCount](../../FlexCel.Core/ExcelFile/CommentRowCount.md)
* [ExcelFile.CommentCountRow](../../FlexCel.Core/ExcelFile/CommentCountRow.md)
* [ExcelFile.GetCommentRow](../../FlexCel.Core/ExcelFile/GetCommentRow.md)
* [ExcelFile.GetCommentRowCol](../../FlexCel.Core/ExcelFile/GetCommentRowCol.md)
* [ExcelFile.GetComment](../../FlexCel.Core/ExcelFile/GetComment.md)
* [ExcelFile.SetCommentRow\(Int32, Int32, String, TImageProperties\)](../../FlexCel.Core/ExcelFile/SetCommentRow.md#excelfilesetcommentrowint32-int32-string-timageproperties)
* [ExcelFile.GetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/GetCommentPropertiesRow.md)
* [ExcelFile.SetCommentPropertiesRow](../../FlexCel.Core/ExcelFile/SetCommentPropertiesRow.md)
* [ExcelFile.SetCommentProperties](../../FlexCel.Core/ExcelFile/SetCommentProperties.md)

