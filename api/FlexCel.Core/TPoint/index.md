---
uid: TPoint
description: TPoint
---

# TPoint Structure

Represents a point on X,Y coordinates\. We used instead of System\.Drawing\.Point because we do not want references to System\.Drawing  \(because \.NET 3\.0 applications do not need GDI\+\)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TPoint</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TPoint](TPoint.md)|Creates a new point\.<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|True if both objects are equal\.<br />|
|[GetHashCode](GetHashCode.md)|Hash code for the point\.<br />|


## Operators

|Name|Description|
|---|---|
|[Implicit Conversion](op_Implicit.md)|**Overloaded<br />**  [Implicit conversion from TPoint to Point](op_Implicit.md#implicit-conversion-from-tpoint-to-point)<br />  [Implicit conversion from Point to TPoint](op_Implicit.md#implicit-conversion-from-point-to-tpoint)<br />|


## Properties

|Name|Description|
|---|---|
|[X](X.md)|X coord\.<br />|
|[Y](Y.md)|Y coord\.<br />|


