---
uid: TZippyReader.Dispose
description: TZippyReader.Dispose
---

# TZippyReader\.Dispose Method

## Overloads

* [TZippyReader\.Dispose](#tzippyreaderdispose)
* [TZippyReader\.Dispose\(Boolean\)](#tzippyreaderdisposeboolean)

# TZippyReader\.Dispose
Releases all resources used by the [TZippyReader](../TZippyReader/index.md) object\.


## Remarks

Call [Dispose](Dispose.md) when you are finished using the [TZippyReader](../TZippyReader/index.md)\. The [Dispose](Dispose.md) method leaves the [TZippyReader](../TZippyReader/index.md) in an unusable state\. After calling [Dispose](Dispose.md), you must release all references to the [TZippyReader](../TZippyReader/index.md) so the garbage collector can reclaim the memory that the [TZippyReader](../TZippyReader/index.md) was occupying\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Dispose()</code></pre>

## See also

* [TZippyReader](../TZippyReader/index.md)

# TZippyReader\.Dispose\(Boolean\)
See dispose pattern\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected virtual void Dispose(Boolean disposing)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**disposing**|Boolean|If set to `true` this code is called from a Dispose call; if not from a finalizer\.|


## See also

* [TZippyReader](../TZippyReader/index.md)

