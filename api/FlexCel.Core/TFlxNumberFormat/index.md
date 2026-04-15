---
uid: TFlxNumberFormat
description: TFlxNumberFormat
---

# TFlxNumberFormat Class

Static class to convert cells to formatted strings\. It uses format strings from Excel, that are different to those on \.net, so we have to try to reconcile the diffs\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static class TFlxNumberFormat</code></pre>

## Methods

|Name|Description|
|---|---|
|[FormatValue](FormatValue.md)|**Overloaded<br />**  [FormatValue\(Object, String, ExcelFile\)](FormatValue.md#tflxnumberformatformatvalueobject-string-excelfile)<br />  [FormatValue\(Object, String, TUIColor, ExcelFile\)](FormatValue.md#tflxnumberformatformatvalueobject-string-tuicolor-excelfile)<br />  [FormatValue\(Object, String, TUIColor, ExcelFile, Boolean\)](FormatValue.md#tflxnumberformatformatvalueobject-string-tuicolor-excelfile-boolean)<br />  [FormatValue\(Object, String, TUIColor, ExcelFile, Boolean, Boolean\)](FormatValue.md#tflxnumberformatformatvalueobject-string-tuicolor-excelfile-boolean-boolean)<br />  [FormatValue\(Object, String, TUIColor, ExcelFile, Boolean, Boolean, TAdaptativeFormats\)](FormatValue.md#tflxnumberformatformatvalueobject-string-tuicolor-excelfile-boolean-boolean-tadaptativeformats)<br />  [FormatValue\(Object, String, TUIColor, ExcelFile, Boolean, Boolean, Int32, TAdaptativeFormats\)](FormatValue.md#tflxnumberformatformatvalueobject-string-tuicolor-excelfile-boolean-boolean-int32-tadaptativeformats)<br />|
|[HasDate](HasDate.md)|Returns true if the format string has a date\.<br />|
|[HasDateOrTime](HasDateOrTime.md)|Returns true if the format string has a date or a time\.<br />|
|[HasTime](HasTime.md)|Returns true if the format string has a time\.<br />|
|[PercentCount](PercentCount.md)|Returns the number of % sign in a cell\. Each % in the format string multiplies the value by 100, so 0\.1 formatted as "0%" will display as 10% and formatted as 0%% will display as 1000%%\.<br />|


## Properties

|Name|Description|
|---|---|
|[RegionalDateString](RegionalDateString.md)|Returns the string used on a standard date on the current locale|
|[RegionalDate&#8203;Time&#8203;String](RegionalDateTimeString.md)|Returns the string used on a standard date and time on the current locale|


## Events

|Name|Description|
|---|---|
|[CultureCreating](CultureCreating.md)|Fires before a culture is created\. Read [Localized Month Names](xref:LocalizedMonthNames) for more information on how to use it\.<br />Note that this event is static and it applies to the whole app\.<br />|


