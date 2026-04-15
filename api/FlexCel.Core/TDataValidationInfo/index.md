---
uid: TDataValidationInfo
description: TDataValidationInfo
---

# TDataValidationInfo Class

Contains the information to define a data validation in a range of cells\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TDataValidationInfo: IComparable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TDataValidationInfo](TDataValidationInfo.md)|**Overloaded<br />**  [TDataValidationInfo](TDataValidationInfo.md#tdatavalidationinfotdatavalidationinfo)<br />  [TDataValidationInfo\(TDataValidationDataType, TDataValidationConditionType, String, String, Boolean, Boolean, Boolean, Boolean, String, String, Boolean, String, String, TDataValidationIcon\)](TDataValidationInfo.md#tdatavalidationinfotdatavalidationinfotdatavalidationdatatype-tdatavalidationconditiontype-string-string-boolean-boolean-boolean-boolean-string-string-boolean-string-string-tdatavalidationicon)<br />|


## Methods

|Name|Description|
|---|---|
|[CompareTo](CompareTo.md)|Compares the object with other\.<br />|
|[Equals](Equals.md)|Returns true if both objects are equal\.<br />|
|[GetHashCode](GetHashCode.md)|Returns a hashcode for the object\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[GreaterThan](op_GreaterThan.md)|Returns true if o1 is bigger than o2\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects are not equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[LessThan](op_LessThan.md)|Returns true if o1 is less than o2\.<br />|


## Properties

|Name|Description|
|---|---|
|[Condition](Condition.md)|Condition used to apply the data validation\.<br />|
|[ErrorBoxCaption](ErrorBoxCaption.md)|Caption of the Error Alert box\. Note that this text cannot be longer than 32 characters\.<br />Extra characters will be truncated\. If this parameter is null, the default Error alert will be displayed\.<br />If [ShowErrorBox](ShowErrorBox.md) is false, this parameter does nothing\.<br />|
|[ErrorBoxText](ErrorBoxText.md)|Text on the Error Alert box\. Note that this text cannot be longer than 225 characters\.<br />Extra characters will be truncated\. If this parameter is null, the default Error alert will be displayed\.<br />If [ShowErrorBox](ShowErrorBox.md) is false, this parameter does nothing\.<br />|
|[ErrorIcon](ErrorIcon.md)|Icon to display in the error box\.<br />|
|[ExplicitList](ExplicitList.md)|If true, [FirstFormula](FirstFormula.md) contains a list of values\.<br />In this case, Formula1 **must** be a formula of the type: ="string", where string is a list of values separated by Character\(0\)\.<br />For example, in C\# Formula1 could be: *="&#8203;Apples\\0Lemmons\\0Melons*   In Delphi\.NET, Formula1 could be: *'="Apples' \+ \#0 \+ 'Lemmons' \+ \#0 \+ 'Melons'*|
|[FirstFormula](FirstFormula.md)|Formula for the first condition of the data validation\. The text of the formula is limited to 255 characters\.<br />If [ExplicitList](ExplicitList.md) is true, this formula can contain a list of values\.<br /><br />Note that with **relative** references, we always consider "A1" to be the cell where the data validation is\. This means that the formula: "=$A$1 \+ A1" when evaluated in Cell B8, will read "=$A$1 \+ B8"\. To provide a negative offset, you need to wrap the formula\.<br />For example "=A1048575" will evaluate to B7 when evaluated in B8\.<br />|
|[IgnoreEmptyCells](IgnoreEmptyCells.md)|If true Empty cells will not trigger data validation errors\.<br />|
|[ImeMode](ImeMode.md)|The IME \(input method editor\) mode enforced by this data validation\.<br />|
|[InCellDropDown](InCellDropDown.md)|When the [ValidationType](ValidationType.md) parameter is a list, this property indicates whether to display a drop down box or not\.<br />|
|[InputBoxCaption](InputBoxCaption.md)|Caption of the Input Message box\. Note that this text cannot be longer than 32 characters\.<br />Extra characters will be truncated\. If this parameter is null, the Input box will display the default message\.<br />if [ShowInputBox](ShowInputBox.md) is false, this parameter does nothing\.<br />|
|[InputBoxText](InputBoxText.md)|Text on the Input Message box\. Note that this text cannot be longer than 255 characters\.<br />Extra characters will be truncated\. If this parameter is null, the Input box will display the default message\.<br />if [ShowInputBox](ShowInputBox.md) is false, this parameter does nothing\.<br />|
|[SecondFormula](SecondFormula.md)|Formula for the second condition of the data validation, if it has two conditions\. The text of the formula is limited to 255 characters\.<br /><br />Note that with **relative** references, we always consider "A1" to be the cell where the data validation is\. This means that the formula: "=$A$1 \+ A1" when evaluated in Cell B8, will read "=$A$1 \+ B8"\. To provide a negative offset, you need to wrap the formula\.<br />For example "=A1048575" will evaluate to B7 when evaluated in B8\.<br />|
|[ShowErrorBox](ShowErrorBox.md)|If true, an error box dialog will be shown when the user enters an invalid value\.<br />|
|[ShowInputBox](ShowInputBox.md)|If true, a box showing a message will be shown when the user selecte the cell\.<br />|
|[ValidationType](ValidationType.md)|Type of validation we will be doing\.<br />|


