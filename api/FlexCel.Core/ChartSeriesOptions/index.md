---
uid: ChartSeriesOptions
description: ChartSeriesOptions
---

# ChartSeriesOptions Class

Options for the whole series or for a data point inside it\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class ChartSeriesOptions: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[ChartSeriesOptions](ChartSeriesOptions.md)|Creates a new instance of ChartSeriesOptions\. Objects will be cloned, so you can change their values later and they will not change the value on this class\.<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[FillOptions](FillOptions.md)|Fill options for the series or point\.<br />|
|[LineOptions](LineOptions.md)|Line options for the series or point\.<br />|
|[MarkerOptions](MarkerOptions.md)|Color and shape of the markers on Line and Scatter charts\.<br />|
|[MiscOptions](MiscOptions.md)|Other options not related to the specific parts\.<br />|
|[PieOptions](PieOptions.md)|If the chart type is pie, options for the pie\. If it is not a pie chart, this value has no meaning\.<br />|
|[PointNumber](PointNumber.md)|Point number where this options apply\. \-1 means that the options apply for the whole series\.<br />|
|[XlsxMode](XlsxMode.md)|If true, the chart was created by an xlsx\-capable Excel version \(2007 or newer\) and so has different defaults\.<br />For example, it will have different automatic colors for the series\.<br />|


