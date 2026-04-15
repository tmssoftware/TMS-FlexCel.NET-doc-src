---
uid: ExcelFile.SplitWindow
description: ExcelFile.SplitWindow
---

# ExcelFile\.SplitWindow Method

This command is equivalent to Menu\->Window\->Split\. It will split the window in 4 regions\. Note that because Excel works this way, when you [FreezePanes](FreezePanes.md) the windows are unsplitted and vice\-versa See also [GetSplitWindow](GetSplitWindow.md) This property can work in different windows depending on the value of [ActiveWindow](ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SplitWindow(Int32 xOffset, Int32 yOffset)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xOffset**|Int32|Offset from the left on 1/20 of a point\. Zero for no vertical split\.|
||**yOffset**|Int32|Offset from the top on 1/20 of a point\. Zero for no horizontal split\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

