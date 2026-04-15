---
uid: TGdipUIPen.TGdipUIPen
description: TGdipUIPen.TGdipUIPen
---

# TGdipUIPen\.TGdipUIPen Constructor

Creates a new UIPen which encapsulates an existing GDI\+ Pen\. Note that if you are encapsulating a pen from Pens\.Color class, you need to pass false in aNeedsDispose, since this class shouldn't dispose the pen when disposing the class\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public TGdipUIPen(Pen aPen, Boolean aNeedsDispose)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPen**|Pen|GDI\+ pen which will define this pen\.|
||**aNeedsDispose**|Boolean|If true, this class will own the GDI\+ pen, and dispose it when you dispose the class\. If false, the GDI\+ pen will not be disposed when disposing this class\.<br />**If you are using a pen from Pens class, you should set this to false\.** We don't want to dispose system pens\.|


## See also

* [TGdipUIPen](../TGdipUIPen/index.md)

