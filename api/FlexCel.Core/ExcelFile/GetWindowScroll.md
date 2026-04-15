---
uid: ExcelFile.GetWindowScroll
description: ExcelFile.GetWindowScroll
---

# ExcelFile\.GetWindowScroll Method

## Overloads

* [ExcelFile\.GetWindowScroll](#excelfilegetwindowscroll)
* [ExcelFile\.GetWindowScroll\(TPanePosition\)](#excelfilegetwindowscrolltpaneposition)

# ExcelFile\.GetWindowScroll
Returns the window scroll for the main pane\.
This property can work in different windows depending on the value of [ActiveWindow](ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TCellAddress/index.md">TCellAddress</a> GetWindowScroll()</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetWindowScroll\(TPanePosition\)
Returns the window scroll for a specified pane\.
This property can work in different windows depending on the value of [ActiveWindow](ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TCellAddress/index.md">TCellAddress</a> GetWindowScroll(<a href="../TPanePosition.md">TPanePosition</a> panePosition)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**panePosition**|[TPanePosition](../TPanePosition.md)|Pane to return\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

