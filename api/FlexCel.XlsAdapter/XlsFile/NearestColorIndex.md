---
uid: XlsFile.NearestColorIndex
description: XlsFile.NearestColorIndex
---

# XlsFile\.NearestColorIndex Method

## Overloads

* [XlsFile\.NearestColorIndex\(TUIColor\)](#xlsfilenearestcolorindextuicolor)
* [XlsFile\.NearestColorIndex\(TUIColor, Boolean\[\]\)](#xlsfilenearestcolorindextuicolor-boolean)

# XlsFile\.NearestColorIndex\(TUIColor\)
Returns the most similar entry on the excel palette for a given color\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 NearestColorIndex(<a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Color we want to use\.|


## Returns

Most similar color on the Excel palette\.

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.NearestColorIndex\(TUIColor, Boolean\[\]\)
**IMPORTANT:** Since FlexCel 5\.1, using [ExcelFile.OptimizeColorPalette](../../FlexCel.Core/ExcelFile/OptimizeColorPalette.md) before saving should normally be used instead of this method to get an optimized palette\. Just enter the true colors in FlexCel, and call [ExcelFile.OptimizeColorPalette](../../FlexCel.Core/ExcelFile/OptimizeColorPalette.md) before saving\.

Returns the most similar entry on the excel palette for a given color\.
If UsedColors is not null, it will try to modify the Excel color palette to get a better match on the color, modifying among the not used colors\.
Note that modifying the standard palette might result on a file that is not easy to edit on Excel later, since it does not have the standard Excel colors\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 NearestColorIndex(<a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> value, Boolean[] UsedColors)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Color we want to use\.|
||**UsedColors**|Boolean\[\]|If null, this behaves like the standard NearestColorIndex\.<br />To get a list of used colors for the first call, use [ExcelFile.GetUsedPaletteColors](../../FlexCel.Core/ExcelFile/GetUsedPaletteColors.md)\.<br />After the first call, keep using the same UsedColors structure and do not call GetUsedPaletteColors again, to avoid overwriting colors that are not yet inserted into the xls file with new ones\. You can call GetUsedPaletteColors only after you added the format with [ExcelFile.AddFormat](../../FlexCel.Core/ExcelFile/AddFormat.md)|


## Returns

Most similar color on the Excel palette\.

## See also

* [XlsFile](../XlsFile/index.md)

