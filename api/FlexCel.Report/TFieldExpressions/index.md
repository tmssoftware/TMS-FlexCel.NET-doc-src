---
uid: TFieldExpressions
description: TFieldExpressions
---

# TFieldExpressions\<T> Class

A class to store compiled expressions to access fields in a [TLinqDataTable](../TLinqDataTable/index.md)\.
This is faster than reading the field values with reflection\. Field expressions will be created on demand, so if you never use a field, an expression for it won't be created\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public class TFieldExpressions&lt;T&gt;</code></pre>

## Type Parameters

|Type Parameter|Description|
|---|---|
|**T**|Type of the expression\.|


## Constructors

|Name|Description|
|---|---|
|[TFieldExpressions](TFieldExpressions.md)|Creates a new instance and assigns it to an array of PropertyInfo\.<br />|


## Methods

|Name|Description|
|---|---|
|[GetNestedProp](GetNestedProp.md)|Gets a compiled expression for a nested property|
|[GetNestedProp&#8203;Expression\<&#8203;Q>](GetNestedPropExpression.md)|Gets an expression for a nested property\.<br />|


## Properties

|Name|Description|
|---|---|
|[this\[\]](this.md)|Gets the compiled expression for the needed field\.<br />|


