---
uid: TFormula.TFormula
description: TFormula.TFormula
---

# TFormula\.TFormula Constructor

## Overloads

* [TFormula\.TFormula](#tformulatformula)
* [TFormula\.TFormula\(String\)](#tformulatformulastring)
* [TFormula\.TFormula\(String, Object\)](#tformulatformulastring-object)
* [TFormula\.TFormula\(String, Object, TFormulaSpan\)](#tformulatformulastring-object-tformulaspan)

# TFormula\.TFormula
Creates an empty Excel formula

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TFormula()</code></pre>

## See also

* [TFormula](../TFormula/index.md)

# TFormula\.TFormula\(String\)
Creates a formula with the corresponding text and result=null\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TFormula(String aText)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aText**|String|Formula Text|


## See also

* [TFormula](../TFormula/index.md)

# TFormula\.TFormula\(String, Object\)
Creates a formula with the corresponding text and result\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TFormula(String aText, Object aResult)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aText**|String|Formula Text|
||**aResult**|Object|Formula Result|


## See also

* [TFormula](../TFormula/index.md)

# TFormula\.TFormula\(String, Object, TFormulaSpan\)
Creates a formula that spans to more than one row or column\. Use it to create multicell array formulas or what\-if tables\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TFormula(String aText, Object aResult, <a href="../TFormulaSpan/index.md">TFormulaSpan</a> aSpan)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aText**|String|Formula Text|
||**aResult**|Object|Formula Result\. You will normally want to set this to null, as it will be recalculated by FlexCel\.|
||**aSpan**|[TFormulaSpan](../TFormulaSpan/index.md)|How many rows and columns this formula will span, and in which position for the array the formula is\.|


## See also

* [TFormula](../TFormula/index.md)

