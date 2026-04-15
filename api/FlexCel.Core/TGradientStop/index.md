---
uid: TGradientStop
description: TGradientStop
---

# TGradientStop Structure

Represents one of the points in a Gradient definition for an Excel cell\. Note that drawings \(autoshapes, charts, etc\) use a different Gradient definition: [TDrawingGradientStop](../TDrawingGradientStop/index.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TGradientStop</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TGradientStop](TGradientStop.md)|Creates a new Gradient stop\.<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Compares 2 instances of this struct\.<br />|
|[Equals](Equals.md)|Returns if this struct has the same values as other one\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this struct\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both gradient stops are equal\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true if o1 is bigger than o2\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both gradient stops are different\.<br />|
|[LessThan](op_LessThan.md)|Returns true if o1 is less than o2\.<br />|


## Properties

|Name|Description|
|---|---|
|[Color](Color.md)|Color for this definition\.<br />|
|[Position](Position.md)|This value must be between 0 and 1, and represents the position in the gradient where the [Color](Color.md) in this structure is pure\.<br />|


