---
uid: TFlxChartFont
description: TFlxChartFont
---

# TFlxChartFont Class

A TFlxFont with Scaling factor\. Scaling factor might be different than 1 if the chart has Autosize Fonts\. To get the real value of the font, you need to multiply by the factor\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TFlxChartFont: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TFlxChartFont](TFlxChartFont.md)|**Overloaded<br />**  [TFlxChartFont](TFlxChartFont.md#tflxchartfonttflxchartfont)<br />  [TFlxChartFont\(TFlxFont\)](TFlxChartFont.md#tflxchartfonttflxchartfonttflxfont)<br />  [TFlxChartFont\(String, Int32\)](TFlxChartFont.md#tflxchartfonttflxchartfontstring-int32)<br />  [TFlxChartFont\(String, Int32, Boolean\)](TFlxChartFont.md#tflxchartfonttflxchartfontstring-int32-boolean)<br />  [TFlxChartFont\(String, Int32, TExcelColor, TFlxFontStyles, TFlxUnderline, TFontScheme\)](TFlxChartFont.md#tflxchartfonttflxchartfontstring-int32-texcelcolor-tflxfontstyles-tflxunderline-tfontscheme)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Return a deep copy of the copy\.<br />|


## Properties

|Name|Description|
|---|---|
|[Font](Font.md)|Actual information for the font\.<br />|
|[IsCalculated](IsCalculated.md)|If true, this font was calculated from defaults, and didn't had a real value in the file\.<br />If the font is calculated, then you shouldn't set it when setting a font\.<br />|
|[Scale](Scale.md)|Scale for the font\. Multiply by this value to get the real size in points\.<br />|


