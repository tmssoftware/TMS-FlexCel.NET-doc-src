---
uid: TRichString.Replace
description: TRichString.Replace
---

# TRichString\.Replace Method

## Overloads

* [TRichString\.Replace\(String, String\)](#trichstringreplacestring-string)
* [TRichString\.Replace\(String, String, Boolean\)](#trichstringreplacestring-string-boolean)

# TRichString\.Replace\(String, String\)
Replaces all oldValue strings with newValue strings inside the RichString\. \(case sensitive\)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TRichString/index.md">TRichString</a> Replace(String oldValue, String newValue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**oldValue**|String|String to replace\.|
||**newValue**|String|String that will replace oldValue|


## Returns

A new TRichString with all oldValues replaced with newValues\.

## See also

* [TRichString](../TRichString/index.md)

# TRichString\.Replace\(String, String, Boolean\)
Replaces all oldValue strings with newValue strings inside the RichString\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TRichString/index.md">TRichString</a> Replace(String oldValue, String newValue, Boolean CaseInsensitive)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**oldValue**|String|String to replace\.|
||**newValue**|String|String that will replace oldValue|
||**CaseInsensitive**|Boolean|If true, it will not take care of case for the search\.|


## Returns

A new TRichString with all oldValues replaced with newValues\.

## See also

* [TRichString](../TRichString/index.md)

