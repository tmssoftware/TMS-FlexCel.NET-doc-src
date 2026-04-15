---
uid: ExcelFile.FreezePanes
description: ExcelFile.FreezePanes
---

# ExcelFile\.FreezePanes Method

This command is equivalent to Menu\->Window\->Freeze Panes\. It will freeze the rows and columns above and to the left from cell\. Note that because Excel works this way, when you [SplitWindow](SplitWindow.md) the panes are suppressed and vice\-versa See also [GetFrozenPanes](GetFrozenPanes.md) This property can work in different windows depending on the value of [ActiveWindow](ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void FreezePanes(<a href="../TCellAddress/index.md">TCellAddress</a> cell)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**cell**|[TCellAddress](../TCellAddress/index.md)|All rows and columns above and to the left of this cell will be frozen\. Set it to null or "A1" to unfreeze the panes\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

