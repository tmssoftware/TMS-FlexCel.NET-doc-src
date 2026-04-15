---
uid: TTokenList
description: TTokenList
---

# TTokenList Class

A list of tokens which create a formula\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TTokenList: IEnumerable&lt;<a href="../TToken/index.md">TToken</a>&gt;</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TTokenList](TTokenList.md)|**Overloaded<br />**  [TTokenList](TTokenList.md#ttokenlistttokenlist)<br />  [TTokenList\(Int32\)](TTokenList.md#ttokenlistttokenlistint32)<br />|


## Methods

|Name|Description|
|---|---|
|[Add](Add.md)|Adds a new token to the end of the list\.<br />|
|[Clear](Clear.md)|Removes all tokens from the list\.<br />|
|[GetEnumerator](GetEnumerator.md)|Returns the enumerator for the class\.<br />|
|[Insert](Insert.md)|Inserts a specific token into the list at a given position \(0 based\)\.<br />|
|[RemoveAt](RemoveAt.md)|Removes the token at index\.<br />|


## Properties

|Name|Description|
|---|---|
|[Count](Count.md)|The number of tokens in the list\.<br />|
|[IsArrayFormula](IsArrayFormula.md)|If true, the tokens in this list refer to an array formula\.<br />|
|[Span](Span.md)|This property only applies if [IsArrayFormula](IsArrayFormula.md) is true\. It has the range for the array formula\.<br />|
|[this\[\]](this.md)|Gets or sets the token at the given index\.<br />|


