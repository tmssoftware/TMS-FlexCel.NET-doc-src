---
uid: TBarChartOptions
description: TBarChartOptions
---

# TBarChartOptions Class

Options for a Bar or Column chart\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TBarChartOptions: <a href="../TChartOptions/index.md">TChartOptions</a>, <a href="../IStackedOptions/index.md">IStackedOptions</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TBarChartOptions](TBarChartOptions.md)|**Overloaded<br />**  [TBarChartOptions\(Boolean, Double, Double, Boolean, TStackedMode, ChartLineOptions\)](TBarChartOptions.md#tbarchartoptionstbarchartoptionsboolean-double-double-boolean-tstackedmode-chartlineoptions)<br />  [TBarChartOptions\(Int32, Boolean, Int32, Double, Double, Boolean, TStackedMode, Boolean, ChartSeriesOptions, TDataLabel, ChartLineOptions\)](TBarChartOptions.md#tbarchartoptionstbarchartoptionsint32-boolean-int32-double-double-boolean-tstackedmode-boolean-chartseriesoptions-tdatalabel-chartlineoptions)<br />|


## Methods

|Name|Description|
|---|---|
|[IsStacked](IsStacked.md)|Returns true is the chart is stacked, either normally or 100% stacked\.<br />|


## Properties

|Name|Description|
|---|---|
|[BarOverlap](BarOverlap.md)|Space between bars in percent of the bar width\.<br />|
|[CategoriesGap](CategoriesGap.md)|Space between categories in percent of bar width\.<br />|
|[HasShadow](HasShadow.md)|True if the bars have shadows\.<br />|
|[Horizontal](Horizontal.md)|If true, bars are horizontal and this is a bar chart\. If false, bars are vertical and this is a column chart\.<br />|
|[SeriesLines](SeriesLines.md)|Line style for the Lines between Series if they exist, null otherwise\.<br />|
|[StackedMode](StackedMode.md)|[TStackedMode](../TStackedMode.md) of the chart\.<br />|


