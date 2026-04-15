---
uid: TXlsCellRange
description: TXlsCellRange
---

# TXlsCellRange Class

An Excel Cell range, 1\-based\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TXlsCellRange: ICloneable</code></pre>

## Fields

|Name|Description|
|---|---|
|[Bottom](Bottom.md)|Last row on range\.<br />|
|[Left](Left.md)|First column on range\.<br />|
|[Right](Right.md)|Last column on range\.<br />|
|[Top](Top.md)|First row on range\.<br />|


## Constructors

|Name|Description|
|---|---|
|[TXlsCellRange](TXlsCellRange.md)|**Overloaded<br />**  [TXlsCellRange](TXlsCellRange.md#txlscellrangetxlscellrange)<br />  [TXlsCellRange\(String\)](TXlsCellRange.md#txlscellrangetxlscellrangestring)<br />  [TXlsCellRange\(Int32, Int32, Int32, Int32\)](TXlsCellRange.md#txlscellrangetxlscellrangeint32-int32-int32-int32)<br />|


## Methods

|Name|Description|
|---|---|
|[CalcTopCell](CalcTopCell.md)|Returns the minimum top and left coordinates for an array of ranges\. If for example you have C7 and D5, this method will return C5|
|[Clone](Clone.md)|Returns a copy of the original range\.<br />|
|[Contains](Contains.md)|Returns true if the cell is inside the range\.<br />|
|[Dec](Dec.md)|Returns a COPY of the range decremented by one\.<br />|
|[Equals](Equals.md)|Returns true if both objects are equal\.<br />|
|[FullRange](FullRange.md)|Creates a range with all cells on the sheet \(65536 rows x 256 columns in Excel 97\-2003\)|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|
|[HasCol](HasCol.md)|True if the specified column is in the range|
|[HasRow](HasRow.md)|True if the specified row is in the range|
|[Inc](Inc.md)|Returns a COPY of the range incremented by one\.<br />|
|[Offset](Offset.md)|Creates a new range with the start at newTopRow, newLeftCol\.<br />|
|[ToString](ToString.md)|A human\-readable representation of the range\.<br />|
|[Transpose](Transpose.md)|Returns the range transposed, rows by columns\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects do not have the same value\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|


## Properties

|Name|Description|
|---|---|
|[CellRef](CellRef.md)|Gets or sets the string that defines the 2D\-range in A1 notation\.<br />|
|[ColCount](ColCount.md)|Number of columns on the range\.<br />|
|[IsOneCell](IsOneCell.md)|Returns true if the range has only one cell\.<br />|
|[RowCount](RowCount.md)|Number of rows on the range\.<br />|


