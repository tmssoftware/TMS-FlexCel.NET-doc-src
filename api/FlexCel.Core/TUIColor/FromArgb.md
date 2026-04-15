---
uid: TUIColor.FromArgb
description: TUIColor.FromArgb
---

# TUIColor\.FromArgb Method

## Overloads

* [TUIColor\.FromArgb\(Int32, TUIColor\)](#tuicolorfromargbint32-tuicolor)
* [TUIColor\.FromArgb\(Int32, Int32, Int32\)](#tuicolorfromargbint32-int32-int32)
* [TUIColor\.FromArgb\(Int32, Int32, Int32, Int32\)](#tuicolorfromargbint32-int32-int32-int32)

# TUIColor\.FromArgb\(Int32, TUIColor\)
Returns a color base in other color but with a different transparency\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIColor/index.md">TUIColor</a> FromArgb(Int32 alpha, <a href="../TUIColor/index.md">TUIColor</a> aColor)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**alpha**|Int32|Alpha value for the new color \(between 0 and 255\)|
||**aColor**|[TUIColor](../TUIColor/index.md)|Source color\.|


## See also

* [TUIColor](../TUIColor/index.md)

# TUIColor\.FromArgb\(Int32, Int32, Int32\)
Creates a color from Red, Green and Blue components without transparency\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIColor/index.md">TUIColor</a> FromArgb(Int32 red, Int32 green, Int32 blue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**red**|Int32|Red component, between 0 and 255\.|
||**green**|Int32|Red component, between 0 and 255\.|
||**blue**|Int32|Blue component, between 0 and 255\.|


## See also

* [TUIColor](../TUIColor/index.md)

# TUIColor\.FromArgb\(Int32, Int32, Int32, Int32\)
Creates a color from Red, Green and Blue components with transparency\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIColor/index.md">TUIColor</a> FromArgb(Int32 alpha, Int32 red, Int32 green, Int32 blue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**alpha**|Int32|Alpha component, between 0 \(completely transparent\) and 255 \(completely opaque\)\.|
||**red**|Int32|Red component, between 0 and 255\.|
||**green**|Int32|Red component, between 0 and 255\.|
||**blue**|Int32|Blue component, between 0 and 255\.|


## See also

* [TUIColor](../TUIColor/index.md)

