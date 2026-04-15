---
uid: ExcelFile.InsertVPageBreak
description: ExcelFile.InsertVPageBreak
---

# ExcelFile\.InsertVPageBreak Method

## Overloads

* [ExcelFile\.InsertVPageBreak\(Int32\)](#excelfileinsertvpagebreakint32)
* [ExcelFile\.InsertVPageBreak\(Int32, Boolean\)](#excelfileinsertvpagebreakint32-boolean)

# ExcelFile\.InsertVPageBreak\(Int32\)
Inserts a Vertical Page Break at the specified column\. If there is one already, it will do nothing\.
If the number of pagebreaks is bigger than the maximum Excel can admit, it will add it anyway, but you might get an  exception when saving the file as xls\. Exporting as images or PDF will use those additional page breaks\.
To control what to do when there are too many page breaks, see [ErrorActions](ErrorActions.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void InsertVPageBreak(Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column where to insert the page break All column numbers are 1\-based, and **the breaks occur after the column\.**<br />Note that col can be 0, and this would mean a page break before column 1\. \(which Excel will ignore\)|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.InsertVPageBreak\(Int32, Boolean\)
Inserts a Vertical Page Break at the specified column\. If there is one already, it will do nothing\.
If the number of pagebreaks is bigger than the maximum Excel can admit, it will add it anyway, but you might get an  exception when saving the file as xls\. Exporting as images or PDF will use those additional page breaks\.
To control what to do when there are too many page breaks, see [ErrorActions](ErrorActions.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void InsertVPageBreak(Int32 col, Boolean aGoesAfter)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column where to insert the page break All column numbers are 1\-based, and **the breaks occur after the column\.**<br />Note that col can be 0, and this would mean a page break before column 1\. \(which Excel will ignore\)|
||**aGoesAfter**|Boolean|This is used by FlexCelReport to add page breaks that behave as if they affected the next column, not the column to the left\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

