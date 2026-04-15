---
uid: TProtectedRange.TProtectedRange
description: TProtectedRange.TProtectedRange
---

# TProtectedRange\.TProtectedRange Constructor

## Overloads

* [TProtectedRange\.TProtectedRange](#tprotectedrangetprotectedrange)
* [TProtectedRange\.TProtectedRange\(String, String, TXlsCellRange\[\]\)](#tprotectedrangetprotectedrangestring-string-txlscellrange)

# TProtectedRange\.TProtectedRange
Creates an empty protected range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TProtectedRange()</code></pre>

## See also

* [TProtectedRange](../TProtectedRange/index.md)

# TProtectedRange\.TProtectedRange\(String, String, TXlsCellRange\[\]\)
Creates and initializes a protected range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TProtectedRange(String aName, String aPassword, params <a href="../TXlsCellRange/index.md">TXlsCellRange</a>[] aRanges)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aName**|String|Name for the protected range\.|
||**aPassword**|String|Password to modify the cells\. Keep it null if you don't want to set a password\.|
|params|**aRanges**|[TXlsCellRange](../TXlsCellRange/index.md)\[\]|Ranges of cells where this protected range applies\. You might pass an array of TXlsCellRanges here or just a single TXlsCellRange object\.|


## See also

* [TProtectedRange](../TProtectedRange/index.md)

