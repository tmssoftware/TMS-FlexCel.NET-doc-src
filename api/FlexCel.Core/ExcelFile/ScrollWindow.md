---
uid: ExcelFile.ScrollWindow
description: ExcelFile.ScrollWindow
---

# ExcelFile\.ScrollWindow Method

## Overloads

* [ExcelFile\.ScrollWindow\(Int32, Int32\)](#excelfilescrollwindowint32-int32)
* [ExcelFile\.ScrollWindow\(TPanePosition, Int32, Int32\)](#excelfilescrollwindowtpaneposition-int32-int32)

# ExcelFile\.ScrollWindow\(Int32, Int32\)
Scrolls the window to a specified place\. If the window is split, it will move the left and top panels\.
This property can work in different windows depending on the value of [ActiveWindow](ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void ScrollWindow(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|First visible row\.|
||**col**|Int32|First visible column\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.ScrollWindow\(TPanePosition, Int32, Int32\)
Scrolls the window to a specified place\.
This property can work in different windows depending on the value of [ActiveWindow](ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void ScrollWindow(<a href="../TPanePosition.md">TPanePosition</a> panePosition, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**panePosition**|[TPanePosition](../TPanePosition.md)|Pane to move\. Note that if you move for example the left column of the upper left pane, you will also move the left column of the lower left pane\.|
||**row**|Int32|First visible row\.|
||**col**|Int32|First visible column\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

