---
uid: TXlsNamedRange
description: TXlsNamedRange
---

# TXlsNamedRange Class

An Excel named range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TXlsNamedRange: <a href="../TXlsCellRange/index.md">TXlsCellRange</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TXlsNamedRange](TXlsNamedRange.md)|**Overloaded<br />**  [TXlsNamedRange](TXlsNamedRange.md#txlsnamedrangetxlsnamedrange)<br />  [TXlsNamedRange\(String, Int32, Int32, String\)](TXlsNamedRange.md#txlsnamedrangetxlsnamedrangestring-int32-int32-string)<br />  [TXlsNamedRange\(String, Int32, Int32, Int32, Int32, Int32, Int32, Int32\)](TXlsNamedRange.md#txlsnamedrangetxlsnamedrangestring-int32-int32-int32-int32-int32-int32-int32)<br />  [TXlsNamedRange\(String, Int32, Int32, Int32, Int32, Int32, Int32, Int32, String\)](TXlsNamedRange.md#txlsnamedrangetxlsnamedrangestring-int32-int32-int32-int32-int32-int32-int32-string)<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true if both objects are equal\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[GetInternalName](GetInternalName.md)|Returns the string that corresponds to an internal name\.<br />|
|[GetRanges](GetRanges.md)|**Overloaded<br />**  [GetRanges\(ExcelFile\)](GetRanges.md#txlsnamedrangegetrangesexcelfile)<br />  [GetRanges\(ExcelFile, Int32\)](GetRanges.md#txlsnamedrangegetrangesexcelfile-int32)<br />|
|[IsValidRangeName](IsValidRangeName.md)|Returns true if the string is a valid name for a named range\. Valid names must start with  a letter or an underscore|
|[ToString](ToString.md)|A human\-readable representation of the range\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects do not have the same value\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|


## Properties

|Name|Description|
|---|---|
|[BuiltIn](BuiltIn.md)|True if the range is a built in name\. Built in names are 1 char long\.<br />|
|[CalcExp](CalcExp.md)|True if the range contains a complex function\.<br />|
|[Comment](Comment.md)|Returns the comment associated with the name, if there is one\. Comments are only available in Excel 2007, but they are saved too in xls file format\.<br />|
|[Function](Function.md)|True if the range is a function\.<br />|
|[FunctionGroup](FunctionGroup.md)|Specifies the function group index if the defined name refers to a function\. The function  group defines the general category for the function\. This attribute is used when there is  an add\-in or other code project associated with the file\.<br />|
|[Hidden](Hidden.md)|True if the range is hidden\.<br />|
|[Name](Name.md)|The name of the range\.<br />|
|[NameSheetIndex](NameSheetIndex.md)|The sheet index for the name \(1 based\)\. A named range can have the same name than other as long as they are on different sheets\. The default value\(0\) means a global named range, not tied to any specific sheet\.<br />|
|[OptionFlags](OptionFlags.md)|Options of the range\. You can access the options by using the corresponding properties\. \(Hidden, BuiltIn, etc\)\.<br /><br />You can use this property to set them all at the same time\.<br /><br />You can get the properties by OR'ing the following values:<br /><br />01\. Name is hidden\. Corresponds to the property [Hidden](Hidden.md)\.<br /><br />02\. Name is a function\. Corresponds to the property [Function](Function.md)\.<br /><br />04\. Name is a VB procedure\. If set you also need to set 08 \(name is a macro\)\. Corresponds to the property[...[more]](OptionFlags.md)|
|[Proc](Proc.md)|True if the range is a function on a macro sheet\.<br />|
|[PublishToServer](PublishToServer.md)|Indicates whether the defined name is included in the  version of the workbook that is published to or rendered on a Web or application server\. This is new to Excel 2007\.<br />|
|[RangeFormula](RangeFormula.md)|This is a formula defining the range\. It can be used to define complex ranges\.<br />For example you can use "=&#8203;Sheet1\!&#8203;$A:&#8203;$B,&#8203;Sheet1\!&#8203;$1:&#8203;$2"&#8203;\.<br />When this parameter is set, SheetIndex, Left, Top, Right and Bottom properties have no meaning\.<br /><br />Note that with **relative** references, we always consider "A1" to be the cell where the name is\. This means that the formula: "=$A$1 \+ A1" when evaluated in Cell B8, will read "=$A$1 \+ B8"\. To provide a negative offset, you need to wrap the formula\.<br />For example "=A1048575" will evaluate to B7 when evaluated in B8\.<br />|
|[SheetIndex](SheetIndex.md)|The Sheet index where the row and col properties apply\. 1\-based\. When RangeFormula is set, it is not used\.<br />|
|[VisualBasicProc](VisualBasicProc.md)|True if the range is a Visual Basic Procedure|
|[WorkbookParameter](WorkbookParameter.md)|Indicates that the name is used as a workbook parameter  on a version of the workbook that is published to or rendered on a Web or application server\. This is new to Excel 2007\.<br />|


