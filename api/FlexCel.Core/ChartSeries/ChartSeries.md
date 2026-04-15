---
uid: ChartSeries.ChartSeries
description: ChartSeries.ChartSeries
---

# ChartSeries\.ChartSeries Constructor

## Overloads

* [ChartSeries\.ChartSeries](#chartserieschartseries)
* [ChartSeries\.ChartSeries\(String, String, String\)](#chartserieschartseriesstring-string-string)
* [ChartSeries\.ChartSeries\(String, String, String, Object, Object\[\], Object\[\], String\[\], String\[\], Int32, Int32, Int32\)](#chartserieschartseriesstring-string-string-object-object-object-string-string-int32-int32-int32)

# ChartSeries\.ChartSeries
Creates a new empty instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public ChartSeries()</code></pre>

## See also

* [ChartSeries](../ChartSeries/index.md)

# ChartSeries\.ChartSeries\(String, String, String\)
Creates a new instance with the needed values when adding a new series\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public ChartSeries(String aTitleDefinition, String aDataDefinition, String aCategoriesDefinition)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTitleDefinition**|String|Title of the series\.|
||**aDataDefinition**|String|Formula defining the Data for the series\.|
||**aCategoriesDefinition**|String|Formula defining the Categories for the series\.|


## See also

* [ChartSeries](../ChartSeries/index.md)

# ChartSeries\.ChartSeries\(String, String, String, Object, Object\[\], Object\[\], String\[\], String\[\], Int32, Int32, Int32\)
Creates a new instance and fills it with default values\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public ChartSeries(String aTitleDefinition, String aDataDefinition, String aCategoriesDefinition, Object aTitleValue, Object[] aDataValues, Object[] aCategoriesValues, String[] aDataFormats, String[] aCategoriesFormats, Int32 aChartOptionsIndex, Int32 aSeriesIndex, Int32 aSeriesNumber)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTitleDefinition**|String|Title of the series\.|
||**aDataDefinition**|String|Formula defining the Data for the series\.|
||**aCategoriesDefinition**|String|Formula defining the Categories for the series\.|
||**aTitleValue**|Object|Evaluated value of the series title\.|
||**aDataValues**|Object\[\]|Actual values for the categories\.|
||**aCategoriesValues**|Object\[\]|Actual values for the series\.|
||**aDataFormats**|String\[\]|See [DataFormats](DataFormats.md)|
||**aCategoriesFormats**|String\[\]|See [CategoriesFormats](CategoriesFormats.md)|
||**aChartOptionsIndex**|Int32|Index to the ChartOptions object that applies to this series\.|
||**aSeriesIndex**|Int32|Index of this series on the file\.|
||**aSeriesNumber**|Int32|Series number as shown on the Legend box\. This might be different from the SeriesIndex if the order of the series is changed\.|


## See also

* [ChartSeries](../ChartSeries/index.md)

