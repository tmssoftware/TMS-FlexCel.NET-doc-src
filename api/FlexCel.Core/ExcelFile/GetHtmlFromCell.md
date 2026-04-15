---
uid: ExcelFile.GetHtmlFromCell
description: ExcelFile.GetHtmlFromCell
---

# ExcelFile\.GetHtmlFromCell Method

## Overloads

* [ExcelFile\.GetHtmlFromCell\(Int32, Int32, THtmlVersion, THtmlStyle, Encoding\)](#excelfilegethtmlfromcellint32-int32-thtmlversion-thtmlstyle-encoding)
* [ExcelFile\.GetHtmlFromCell\(Int32, Int32, THtmlVersion, THtmlStyle, Encoding, Boolean\)](#excelfilegethtmlfromcellint32-int32-thtmlversion-thtmlstyle-encoding-boolean)

# ExcelFile\.GetHtmlFromCell\(Int32, Int32, THtmlVersion, THtmlStyle, Encoding\)
Returns the contents of formatted cell as HTML\.
Conditional formats are not applied \(unless includeCellFormatting is true\): you need to call [ConditionallyModifyFormat\(TFlxFormat, Int32, Int32, Boolean, TDrawingConditionalFormat\)](ConditionallyModifyFormat.md#excelfileconditionallymodifyformattflxformat-int32-int32-boolean-tdrawingconditionalformat) to the cell style to get the cell with cf applied\.
If [ShowFormulaText](ShowFormulaText.md) is true, it will return the formula text instead of the value\.
For a list of HTML tags that might be returned, see the **Remarks** section\.


## Remarks

Text will be returned as standard HTML, on the version specified\. This means that  for example a \< sign will be returned as "&amp;lt;"\. For a list of all "&amp;" possible symbols consult any HTML reference\. &amp;\[HexadecimalUnicodeCharacer\] might be returned too\.



Multiple spaces will be returned as "&amp;nbsp;" \(non breaking space\) and line breaks will be returned as \<br> tags\.



The tags that might be returned by this method are:  If htmlStyle is Simple:
* **b** \- Bold\.
* **i** \- Italics\.
* **u** \- Underline\.
* **s** \- Strikeout\.
* **sub** \- Subscript\.
* **sup** \- Superscript\.
* **font** \- Change the used font\. This tag behaves as normal HTML, and you can specify  *color*, *face*, *point\-size* or *size* as attributes\. Size might be between 1 and 7,  and the size in points are 8, 9, 12, 14, 18, 24, 34 for each size\. You can also specify relative sizes \(for example \-1\)


If htmlStyle is CSS: The equivalent CSS style commands to the ones listed under htmlStyle = Simple\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String GetHtmlFromCell(Int32 row, Int32 col, <a href="../THtmlVersion.md">THtmlVersion</a> htmlVersion, <a href="../THtmlStyle.md">THtmlStyle</a> htmlStyle, Encoding encoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**htmlVersion**|[THtmlVersion](../THtmlVersion.md)|Version of the HTML returned\. In XHTML, single tags have a "/" at the end, while in 4\.0 they don't\.|
||**htmlStyle**|[THtmlStyle](../THtmlStyle.md)|Specifies if to use simple tags or CSS for the returned HTML\.|
||**encoding**|Encoding|Encoding for the returned string\. Use UTF\-8 if in doubt\.|


## Returns

An HTML formatted string with the cell contents\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetHtmlFromCell\(Int32, Int32, THtmlVersion, THtmlStyle, Encoding, Boolean\)
Returns the contents of formatted cell as HTML\.
Conditional formats are not applied \(unless includeCellFormatting is true\): you need to call [ConditionallyModifyFormat\(TFlxFormat, Int32, Int32, Boolean, TDrawingConditionalFormat\)](ConditionallyModifyFormat.md#excelfileconditionallymodifyformattflxformat-int32-int32-boolean-tdrawingconditionalformat) to the cell style to get the cell with cf applied\.
If [ShowFormulaText](ShowFormulaText.md) is true, it will return the formula text instead of the value\.
For a list of HTML tags that might be returned, see the **Remarks** section\.


## Remarks

Text will be returned as standard HTML, on the version specified\. This means that  for example a \< sign will be returned as "&amp;lt;"\. For a list of all "&amp;" possible symbols consult any HTML reference\. &amp;\[HexadecimalUnicodeCharacer\] might be returned too\.



Multiple spaces will be returned as "&amp;nbsp;" \(non breaking space\) and line breaks will be returned as \<br> tags\.



The tags that might be returned by this method are:  If htmlStyle is Simple:
* **b** \- Bold\.
* **i** \- Italics\.
* **u** \- Underline\.
* **s** \- Strikeout\.
* **sub** \- Subscript\.
* **sup** \- Superscript\.
* **font** \- Change the used font\. This tag behaves as normal HTML, and you can specify  *color*, *face*, *point\-size* or *size* as attributes\. Size might be between 1 and 7,  and the size in points are 8, 9, 12, 14, 18, 24, 34 for each size\. You can also specify relative sizes \(for example \-1\)


If htmlStyle is CSS: The equivalent CSS style commands to the ones listed under htmlStyle = Simple\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String GetHtmlFromCell(Int32 row, Int32 col, <a href="../THtmlVersion.md">THtmlVersion</a> htmlVersion, <a href="../THtmlStyle.md">THtmlStyle</a> htmlStyle, Encoding encoding, Boolean includeCellFormatting)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**htmlVersion**|[THtmlVersion](../THtmlVersion.md)|Version of the HTML returned\. In XHTML, single tags have a "/" at the end, while in 4\.0 they don't\.|
||**htmlStyle**|[THtmlStyle](../THtmlStyle.md)|Specifies if to use simple tags or CSS for the returned HTML\.|
||**encoding**|Encoding|Encoding for the returned string\. Use UTF\-8 if in doubt\.|
||**includeCellFormatting**|Boolean|If true, the result will include the cell formatting in the formatting\. So if for example a cell is formatted as bold, and the string inside doesn't have formatting, this method will return "\<b>Text\</b>" when includeCellFormatting is true, and just "Text" when it is false\. If this parameter is true, it will also consider the conditional formatting of the cell\.|


## Returns

An HTML formatted string with the cell contents\.

## See also

* [ExcelFile](../ExcelFile/index.md)

