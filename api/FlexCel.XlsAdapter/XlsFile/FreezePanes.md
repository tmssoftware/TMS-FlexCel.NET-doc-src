---
uid: XlsFile.FreezePanes
description: XlsFile.FreezePanes
---

# XlsFile\.FreezePanes Method

This command is equivalent to Menu\->Window\->Freeze Panes\. It will freeze the rows and columns above and to the left from cell\. Note that because Excel works this way, when you [ExcelFile.SplitWindow](../../FlexCel.Core/ExcelFile/SplitWindow.md) the panes are suppressed and vice\-versa See also [ExcelFile.GetFrozenPanes](../../FlexCel.Core/ExcelFile/GetFrozenPanes.md) This property can work in different windows depending on the value of [ExcelFile.ActiveWindow](../../FlexCel.Core/ExcelFile/ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void FreezePanes(<a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> cell)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**cell**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|All rows and columns above and to the left of this cell will be frozen\. Set it to null or "A1" to unfreeze the panes\.|


## See also

* [XlsFile](../XlsFile/index.md)

