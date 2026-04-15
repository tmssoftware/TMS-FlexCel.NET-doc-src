---
uid: TXls3DRange
description: TXls3DRange
---

# TXls3DRange Class

A 3d Excel range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TXls3DRange: <a href="../TXlsCellRange/index.md">TXlsCellRange</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TXls3DRange](TXls3DRange.md)|**Overloaded<br />**  [TXls3DRange](TXls3DRange.md#txls3drangetxls3drange)<br />  [TXls3DRange\(ExcelFile, String\)](TXls3DRange.md#txls3drangetxls3drangeexcelfile-string)<br />  [TXls3DRange\(Int32, Int32, Int32, Int32, Int32, Int32\)](TXls3DRange.md#txls3drangetxls3drangeint32-int32-int32-int32-int32-int32)<br />  [TXls3DRange\(String, Int32, Int32, Int32, Int32, Int32, Int32\)](TXls3DRange.md#txls3drangetxls3drangestring-int32-int32-int32-int32-int32-int32)<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true if both objects are equal\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[SetRange3DRef](SetRange3DRef.md)|Sets the value of the 3d range based on the string that defines the range in A1 notation\.<br />|
|[TrySetRange3DRef](TrySetRange3DRef.md)|Tries to set the value of the 3d range based on the string that defines the range in A1 notation\. If the name can't be set, no data is modified and this method returns false\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects do not have the same value\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|


## Properties

|Name|Description|
|---|---|
|[FileName](FileName.md)|Filename if the range is in a different file\.<br />|
|[IsOneCell](IsOneCell.md)|Returns true if the range has only one cell\.<br />|
|[Sheet1](Sheet1.md)|First sheet of the range\.<br />|
|[Sheet2](Sheet2.md)|Second sheet of the range\.<br />|


