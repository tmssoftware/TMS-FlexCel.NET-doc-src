---
uid: TChartFrameOptions
description: TChartFrameOptions
---

# TChartFrameOptions Class

Description of a box, its coordinates, fill style and line style\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TChartFrameOptions: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TChartFrameOptions](TChartFrameOptions.md)|**Overloaded<br />**  [TChartFrameOptions\(ChartLineOptions, ChartFillOptions, Boolean\)](TChartFrameOptions.md#tchartframeoptionstchartframeoptionschartlineoptions-chartfilloptions-boolean)<br />  [TChartFrameOptions\(Nullable\<TDrawingColor>, Nullable\<Int32>, Nullable\<TDrawingColor>, Boolean\)](TChartFrameOptions.md#tchartframeoptionstchartframeoptionsnullabletdrawingcolor-nullableint32-nullabletdrawingcolor-boolean)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[FillOptions](FillOptions.md)|Fill options for the frame\.<br />|
|[LineOptions](LineOptions.md)|Line options for the frame\.<br />|
|[RoundedCorners](RoundedCorners.md)|If true, the chart frame will have rounded corners\. Note that this value doesn't apply in most places\.<br />One of the only places where you can actually have rounded corners is in the frame about the chart itself\.<br />|
|[XlsxMode](XlsxMode.md)|If true, the chart was created by an xlsx\-capable Excel version \(2007 or newer\) and so has different defaults\.<br />For example, it will have different automatic colors for the series\.<br />|


