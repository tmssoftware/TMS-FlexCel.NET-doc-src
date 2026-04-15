---
uid: CustomizeChartEventArgs
description: CustomizeChartEventArgs
---

# CustomizeChartEventArgs Class

Arguments passed on [FlexCelReport.CustomizeChart](../FlexCelReport/CustomizeChart.md)

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public class CustomizeChartEventArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[CustomizeChart&#8203;Event&#8203;Args](CustomizeChartEventArgs.md)|Creates a new Argument\.<br />|


## Properties

|Name|Description|
|---|---|
|[Chart](Chart.md)|Chart that is being processed\. Modify its properties in this event\.<br />|
|[ChartName](ChartName.md)|Name of the chart\. If this is a chart sheet, then it is the name of the sheet\. Otherwise is the name of the object\.<br />|
|[File](File.md)|The file with the chart\.<br />|


