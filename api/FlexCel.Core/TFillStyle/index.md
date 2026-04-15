---
uid: TFillStyle
description: TFillStyle
---

# TFillStyle Class

Base definition for a Drawing fill style\. This class is abstract, and you should use its descendants like [TSolidFill](../TSolidFill/index.md) or [TGradientFill](../TGradientFill/index.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TFillStyle: IComparable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TFillStyle](TFillStyle.md)|Initializes the fill style\.<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of the fill style\.<br />|
|[CompareTo](CompareTo.md)|Returns \-1 if obj is bigger than this, 0 if both objects are the same, and 1 if obj is smaller than this\.<br />|
|[Equals](Equals.md)|Returns true if this instance has the same data as the object obj\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object|


## Properties

|Name|Description|
|---|---|
|[FillStyleType](FillStyleType.md)|Stores which kind of fill style is used\.<br />|


