---
uid: TShapeOptionList.AsHyperLink
description: TShapeOptionList.AsHyperLink
---

# TShapeOptionList\.AsHyperLink Method

## Overloads

* [TShapeOptionList\.AsHyperLink\(TShapeOption, TDrawingHyperlink\)](#tshapeoptionlistashyperlinktshapeoption-tdrawinghyperlink)
* [TShapeOptionList\.AsHyperLink\(ExcelFile, TShapeOption, TDrawingHyperlink\)](#tshapeoptionlistashyperlinkexcelfile-tshapeoption-tdrawinghyperlink)

# TShapeOptionList\.AsHyperLink\(TShapeOption, TDrawingHyperlink\)
Returns an hyperlink property if it exists, otherwise the default value\.
You will normally want to use this property with [TShapeOption.pihlShape](../TShapeOption.md) since that is the property that holds the link for the objects\. Note that this  overload won't return a LinkBase, you need to call the overload taking an ExcelFile for that\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TDrawingHyperlink/index.md">TDrawingHyperlink</a> AsHyperLink(<a href="../TShapeOption.md">TShapeOption</a> key, <a href="../TDrawingHyperlink/index.md">TDrawingHyperlink</a> Default)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**key**|[TShapeOption](../TShapeOption.md)|Property Name\.|
||**Default**|[TDrawingHyperlink](../TDrawingHyperlink/index.md)|What to return if the property does not exist\.|


## See also

* [TShapeOptionList](../TShapeOptionList/index.md)

# TShapeOptionList\.AsHyperLink\(ExcelFile, TShapeOption, TDrawingHyperlink\)
Returns an hyperlink property if it exists, otherwise the default value\.
You will normally want to use this property with [TShapeOption.pihlShape](../TShapeOption.md) since that is the property that holds the link for the objects\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TDrawingHyperlink/index.md">TDrawingHyperlink</a> AsHyperLink(<a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TShapeOption.md">TShapeOption</a> key, <a href="../TDrawingHyperlink/index.md">TDrawingHyperlink</a> Default)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file containing the hyperlink\. Might be null\. If not null, it is used to search for a hyperlink base\.|
||**key**|[TShapeOption](../TShapeOption.md)|Property Name\.|
||**Default**|[TDrawingHyperlink](../TDrawingHyperlink/index.md)|What to return if the property does not exist\.|


## See also

* [TShapeOptionList](../TShapeOptionList/index.md)

