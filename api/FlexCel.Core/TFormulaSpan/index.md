---
uid: TFormulaSpan
description: TFormulaSpan
---

# TFormulaSpan Structure

This structure is used in formulas that span more than one cell, like some array formulas, or "what\-if" table formulas\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TFormulaSpan</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TFormulaSpan](TFormulaSpan.md)|Creates a new TFormulaSpan and sets its values\.<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true of the 2 FormulaSpans are the same\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|This operator is overridden so you can compare this structure directly with ==|
|[Inequality](op_Inequality.md)|This operator is overriden so you can compare this structure directly with \!=|


## Properties

|Name|Description|
|---|---|
|[ColSpan](ColSpan.md)|How many columns the formula will use\.<br />|
|[IsOneCell](IsOneCell.md)|Returns true if this formula spans over a single cell\. \(the most usual case\)|
|[IsTopLeft](IsTopLeft.md)|Indicates if this is the first formula of the array\. Only the formula that is at the top left cell of the group will be used when setting a formula\. Other formulas will be ignored, so you can copy  formulas in a loop from one place to the other without worring if the cell is at the top left or not\.<br />|
|[RowSpan](RowSpan.md)|How many rows the formula will use\.<br />|


