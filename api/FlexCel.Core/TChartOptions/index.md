---
uid: TChartOptions
description: TChartOptions
---

# TChartOptions Class

Base class for options specific to the type of chart\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TChartOptions: IComparable, IComparable&lt;<a href="../TChartOptions/index.md">TChartOptions</a>&gt;</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TChartOptions](TChartOptions.md)|Creates a new TChartOptions instance\.<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Orders the chart options depending on their z\-order\.<br />|
|[Equals](Equals.md)|Returns true if both objects are equal\.<br />|
|[GetHashCode](GetHashCode.md)|Returns a hashcode for the object\.<br />|
|[IsStacked](IsStacked.md)|Returns true is the chart is stacked, either normally or 100% stacked\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true if o1 is bigger than o2\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects do not have the same value\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[LessThan](op_LessThan.md)|Returns true if o1 is less than o2\.<br />|


## Properties

|Name|Description|
|---|---|
|[AxisNumber](AxisNumber.md)|Axis where this chart group belongs, 0 is primary, 1 is secondary\. In xlsx files it is not used, since the primary or secondary axis is given by the subchart where the series is\.<br />|
|[ChangeColors&#8203;OnEach&#8203;Series](ChangeColorsOnEachSeries.md)|If false, all series will be the same color\.<br />|
|[ChartType](ChartType.md)|Chart Type\.<br />|
|[DefaultLabel](DefaultLabel.md)|Default label properties for this group of charts\.<br />|
|[SeriesOptions](SeriesOptions.md)|Global options for all the series on this chart group\.<br />|
|[ZOrder](ZOrder.md)|Z\-Order of this chart group, with 0 being the bottom\. Chart groups with lower z\-Order are drawn below the ones with higher ones\.<br />|


