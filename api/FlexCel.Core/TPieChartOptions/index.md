---
uid: TPieChartOptions
description: TPieChartOptions
---

# TPieChartOptions Class

Options specific for a Pie chart\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TPieChartOptions: <a href="../TChartOptions/index.md">TChartOptions</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TPieChartOptions](TPieChartOptions.md)|**Overloaded<br />**  [TPieChartOptions\(Boolean, Int32, Boolean, Int32\)](TPieChartOptions.md#tpiechartoptionstpiechartoptionsboolean-int32-boolean-int32)<br />  [TPieChartOptions\(Int32, Boolean, Int32, Int32, Boolean, Int32, Boolean, ChartSeriesOptions, TDataLabel\)](TPieChartOptions.md#tpiechartoptionstpiechartoptionsint32-boolean-int32-int32-boolean-int32-boolean-chartseriesoptions-tdatalabel)<br />|


## Methods

|Name|Description|
|---|---|
|[IsStacked](IsStacked.md)|Returns true is the chart is stacked, either normally or 100% stacked\.<br />|


## Properties

|Name|Description|
|---|---|
|[DoughnutRadius](DoughnutRadius.md)|Radius of the center of the doughnut in Percent\. 0 Means a Pie without hole\.<br />Note that in xls charts, 0 means a Pie chart\. In xlsx, 0 still means a doughnut chart, but without hole in the middle\. It is not possible to have a doughnut chart without hole in xls\.<br />|
|[FirstSliceAngle](FirstSliceAngle.md)|Angle of the first slice in degrees\. It can go from 0 to 359\.<br />|
|[HasShadow](HasShadow.md)|True if the chart lines have shadows\.<br />|
|[IsDoughnut](IsDoughnut.md)|Returns true if the chart is a doughnut chart instead of a pie chart\. In xls charts, a pie chart is just defined as [DoughnutRadius](DoughnutRadius.md) = 0, but in xlsx you can have doughnut charts with [DoughnutRadius](DoughnutRadius.md) = 0\.<br />|


