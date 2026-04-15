---
uid: ChartSeriesOptions.ChartSeriesOptions
description: ChartSeriesOptions.ChartSeriesOptions
---

# ChartSeriesOptions\.ChartSeriesOptions Constructor

Creates a new instance of ChartSeriesOptions\. Objects will be cloned, so you can change their values later and they will not change the value on this class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public ChartSeriesOptions(Int32 aPointNumber, <a href="../ChartSeriesFillOptions/index.md">ChartSeriesFillOptions</a> aFillOptions, <a href="../ChartSeriesLineOptions/index.md">ChartSeriesLineOptions</a> aLineOptions, <a href="../ChartSeriesPieOptions/index.md">ChartSeriesPieOptions</a> aPieOptions, <a href="../ChartSeriesMarkerOptions/index.md">ChartSeriesMarkerOptions</a> aMarkerOptions, <a href="../ChartSeriesMiscOptions/index.md">ChartSeriesMiscOptions</a> aMiscOptions, Boolean aXlsMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPointNumber**|Int32|Point number where this options apply\. \-1 means that the options apply for the whole series\.|
||**aFillOptions**|[ChartSeriesFill&#8203;Options](../ChartSeriesFillOptions/index.md)|Fill options for the series or point\.|
||**aLineOptions**|[ChartSeriesLine&#8203;Options](../ChartSeriesLineOptions/index.md)|Line options for the series or point\.|
||**aPieOptions**|[ChartSeriesPie&#8203;Options](../ChartSeriesPieOptions/index.md)|If the chart type is pie, options for the pie\. If it is not a pie chart, this value has no meaning\.|
||**aMarkerOptions**|[ChartSeriesMarker&#8203;Options](../ChartSeriesMarkerOptions/index.md)|Color and shape of the markers on Line and Scatter charts\.|
||**aMiscOptions**|[ChartSeriesMisc&#8203;Options](../ChartSeriesMiscOptions/index.md)|Misc Options\.|
||**aXlsMode**|Boolean|If true, this is a xlsx chart, which has different automatic colors, etc\.|


## See also

* [ChartSeriesOptions](../ChartSeriesOptions/index.md)

