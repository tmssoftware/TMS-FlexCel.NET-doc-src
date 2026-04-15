---
uid: XlsFile.ScrollWindow
description: XlsFile.ScrollWindow
---

# XlsFile\.ScrollWindow Method

Scrolls the window to a specified place\.
This property can work in different windows depending on the value of [ExcelFile.ActiveWindow](../../FlexCel.Core/ExcelFile/ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void ScrollWindow(<a href="../../FlexCel.Core/TPanePosition.md">TPanePosition</a> panePosition, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**panePosition**|[TPanePosition](../../FlexCel.Core/TPanePosition.md)|Pane to move\. Note that if you move for example the left column of the upper left pane, you will also move the left column of the lower left pane\.|
||**row**|Int32|First visible row\.|
||**col**|Int32|First visible column\.|


## See also

* [XlsFile](../XlsFile/index.md)

