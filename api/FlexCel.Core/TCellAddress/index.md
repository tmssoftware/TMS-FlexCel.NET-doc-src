---
uid: TCellAddress
description: TCellAddress
---

# TCellAddress Class

Small class that can convert between a string reference \("A1"\) into row and col integers \(1,1\)\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TCellAddress</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TCellAddress](TCellAddress.md)|**Overloaded<br />**  [TCellAddress](TCellAddress.md#tcelladdresstcelladdress)<br />  [TCellAddress\(String\)](TCellAddress.md#tcelladdresstcelladdressstring)<br />  [TCellAddress\(Int32, Int32\)](TCellAddress.md#tcelladdresstcelladdressint32-int32)<br />  [TCellAddress\(Int32, Int32, Boolean, Boolean\)](TCellAddress.md#tcelladdresstcelladdressint32-int32-boolean-boolean)<br />  [TCellAddress\(String, Int32, Int32, Boolean, Boolean\)](TCellAddress.md#tcelladdresstcelladdressstring-int32-int32-boolean-boolean)<br />|


## Methods

|Name|Description|
|---|---|
|[CellRefR1C1](CellRefR1C1.md)|Returns the cell reference in the objects in R1C1 notation\.<br />|
|[Clone](Clone.md)|Returns a deep copy of the cell address\.<br />|
|[DecodeColumn](DecodeColumn.md)|Returns 1 for column "A", 2 for "B" and so on\. If the string isn't a valid column name, this method will return \-1\.<br />You normally will just want to create TCellAddress to convert between  cell references \(var cell = new TCellAddress\(row, col\); DoSomething\(&#8203;cell\.&#8203;Cell&#8203;Ref\)&#8203;\.&#8203;<br />But this method could be used in specific cases where you want only the column string and not the full address\.<br />|
|[EncodeColumn](EncodeColumn.md)|Returns "A" for column 1, "B"  for 2 and so on\.<br />|
|[Equals](Equals.md)|Returns true if both objects have the same data\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of this object\.<br />|
|[NameIsReserved](NameIsReserved.md)|Returns true if the string can be a cell reference, like A1 or LVM78, or "R", "C", "TRUE" or "FALSE"\.<br />If this method returns true, you can't name a sheet or a named range with name\.<br />|
|[QuoteSheet](QuoteSheet.md)|Quotes a sheet name if it is needed\. For example, Sheet 1 should be quoted as 'Sheet 1'|
|[ToString](ToString.md)|Returns the cell reference\.<br />|
|[TryParseSheet](TryParseSheet.md)|Parses a string like Sheet1\!A1 into a sheet component and the rest\. If the sheet is quoted \('sheet 1'\) it will be unquoted\.<br />|
|[TrySetCellRef](TrySetCellRef.md)|**Overloaded<br />**  [TrySetCellRef\(String\)](TrySetCellRef.md#tcelladdresstrysetcellrefstring)<br />  [TrySetCellRef\(String, TReferenceStyle, Int32, Int32\)](TrySetCellRef.md#tcelladdresstrysetcellrefstring-treferencestyle-int32-int32)<br />|


## Properties

|Name|Description|
|---|---|
|[CellRef](CellRef.md)|Cell address in Excel A1 notation\. \(For example "A5"\)\.<br />Absolute references \($A$5\) will work too\.<br />|
|[Col](Col.md)|Column index for this reference \(1\-based\)\.<br />|
|[ColAbsolute](ColAbsolute.md)|True if the column is an absolute reference \(as in $A5\)|
|[Row](Row.md)|Row index for this reference \(1\-based\)\.<br />|
|[RowAbsolute](RowAbsolute.md)|True if the row is an absolute reference \(as in A$5\)|
|[Sheet](Sheet.md)|Sheet name of the reference\.<br />|


