---
uid: THtmlColors.GetColor
description: THtmlColors.GetColor
---

# THtmlColors\.GetColor Method

## Overloads

* [THtmlColors\.GetColor\(String\)](#thtmlcolorsgetcolorstring)
* [THtmlColors\.GetColor\(TUIColor\)](#thtmlcolorsgetcolortuicolor)

# THtmlColors\.GetColor\(String\)
Returns a Color struct from an HTML string

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TUIColor/index.md">TUIColor</a> GetColor(String Value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Value**|String|String with color on HTML format\. \(one of the 16 named colors or \#notation\)|


## Returns

The corresponding Color\.

## See also

* [THtmlColors](../THtmlColors/index.md)

# THtmlColors\.GetColor\(TUIColor\)
Returns an HTML color string from a Color struct\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String GetColor(<a href="../TUIColor/index.md">TUIColor</a> Value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Value**|[TUIColor](../TUIColor/index.md)|The color we want to convert\.|


## Returns

String with color on HTML format\. \(one of the 16 named colors or \#notation\)\.

## See also

* [THtmlColors](../THtmlColors/index.md)

