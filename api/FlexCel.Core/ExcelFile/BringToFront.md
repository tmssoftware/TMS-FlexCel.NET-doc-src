---
uid: ExcelFile.BringToFront
description: ExcelFile.BringToFront
---

# ExcelFile\.BringToFront Method

Sends the graphical object to the top layer on the display \(z\-order\) position\. It will show above and will cover all other objects on the sheet\.


## Remarks

This will change the order of the array,  so after calling BringToFront\(i\), position i will have a new object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void BringToFront(Int32 objectIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object to move\. \(1 based\)|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [SendToBack](SendToBack.md)
* [SendForward](SendForward.md)
* [SendBack](SendBack.md)

