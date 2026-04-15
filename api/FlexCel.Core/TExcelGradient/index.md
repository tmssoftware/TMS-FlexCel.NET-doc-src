---
uid: TExcelGradient
description: TExcelGradient
---

# TExcelGradient Class

Represents a gradient fill for a background cell\. This class is abstract, you need to use its children: [TExcelLinearGradient](../TExcelLinearGradient/index.md) and [TExcelRectangularGradient](../TExcelRectangularGradient/index.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TExcelGradient</code></pre>

## Fields

|Name|Description|
|---|---|
|[FGradientType](FGradientType.md)|Type of gradient\.<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Creates a deep copy of this object\.<br />|
|[Equals](Equals.md)|Returns true if both classes contain the same gradient\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[GradientType](GradientType.md)|Type of gradient stored inside this object\.<br />|
|[Stops](Stops.md)|Different colors used in the gradient\. This array must have at least one stop, and no more than 256\.<br />|


