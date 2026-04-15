---
uid: TCharAndPos
description: TCharAndPos
---

# TCharAndPos Structure

A simple structure containing a position and a character\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TCharAndPos</code></pre>

## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|True if both structs are the same\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for the object\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Compares two structures\.<br />|
|[Inequality](op_Inequality.md)|Compares two structures\.<br />|


## Properties

|Name|Description|
|---|---|
|[Char](Char.md)|Character that should go at position\. Note that if this is a surrogate pair \(UTF32\) the string might have 2 UTF16 characters\.<br />|
|[Pos](Pos.md)|Position of the character in the string \(0 based\)\.<br />|


