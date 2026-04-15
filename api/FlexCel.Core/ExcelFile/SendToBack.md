---
uid: ExcelFile.SendToBack
description: ExcelFile.SendToBack
---

# ExcelFile\.SendToBack Method

Sends the graphical object to the bottom layer on the display \(z\-order\) position\. It will show below and will be covered by all other objects on the sheet\.


## Remarks

This will change the order of the array,  so after calling SendToBack\(i\), position i will have a new object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SendToBack(Int32 objectIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object to move\. \(1 based\)|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [SendBack](SendBack.md)
* [SendForward](SendForward.md)
* [BringToFront](BringToFront.md)

