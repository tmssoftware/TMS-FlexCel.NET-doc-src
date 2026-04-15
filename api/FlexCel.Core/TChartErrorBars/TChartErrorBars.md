---
uid: TChartErrorBars.TChartErrorBars
description: TChartErrorBars.TChartErrorBars
---

# TChartErrorBars\.TChartErrorBars Constructor

Creates a new TChartErrorBars instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TChartErrorBars(<a href="../TChartErrorBarDirection.md">TChartErrorBarDirection</a> aDirection, <a href="../TChartErrorBarBarType.md">TChartErrorBarBarType</a> aBarType, <a href="../TChartErrorBarErrorType.md">TChartErrorBarErrorType</a> aErrorType, Boolean aIsTShaped, Double aNumValue, <a href="../ChartLineOptions/index.md">ChartLineOptions</a> aLineOptions, String aCustomDefPlus, Object[] aCustomValuesPlus, String aCustomDefMinus, Object[] aCustomValuesMinus)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aDirection**|[TChartErrorBar&#8203;Direction](../TChartErrorBarDirection.md)|Direction of the error bars\.|
||**aBarType**|[TChartErrorBar&#8203;BarType](../TChartErrorBarBarType.md)|Positive or negative error bars\.|
||**aErrorType**|[TChartErrorBar&#8203;Error&#8203;Type](../TChartErrorBarErrorType.md)|Type of error bar\.|
||**aIsTShaped**|Boolean|If true, the error bar has a top line like a T\.|
||**aNumValue**|Double|Numeric value of the error\. The meaning of this depends in the ErrorType\.|
||**aLineOptions**|[ChartLineOptions](../ChartLineOptions/index.md)|Line options for the error bars, color, line width, etc\. If null, standard options will be used\.|
||**aCustomDefPlus**|String|Definition for the custom error bars in the plus direction\. If the error is not custom this will be null\.|
||**aCustomValuesPlus**|Object\[\]|Values for the custom error bars in the plus direction\. If the error is not custom this will be null\.|
||**aCustomDefMinus**|String|Definition for the custom error bars in the minus direction\. If the error is not custom this will be null\.|
||**aCustomValuesMinus**|Object\[\]|Values for the custom error bars in the minus direction\. If the error is not custom this will be null\.|


## See also

* [TChartErrorBars](../TChartErrorBars/index.md)

