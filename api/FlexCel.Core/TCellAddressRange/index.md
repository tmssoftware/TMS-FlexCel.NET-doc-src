---
uid: TCellAddressRange
description: TCellAddressRange
---

# TCellAddressRange Class

A class with 2 TCellAddress objects marking the start and end of a cell range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TCellAddressRange</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TCellAddressRange](TCellAddressRange.md)|Creates a new instance\. Addresses can't be null\.<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true if both objects have the same data\.<br />|
|[GetHashCode](GetHashCode.md)|HashCode for the object|
|[HasValidAddress](HasValidAddress.md)|Returns true if row1 and col1 are > 0, row2 and col2 >= col1 and row2 and col2 \<= MaxRow and MaxCol|


## Properties

|Name|Description|
|---|---|
|[BottomRight](BottomRight.md)|The cell at the bottom right position in the range\. It can't be null\.<br />|
|[TopLeft](TopLeft.md)|The cell at the top left position in the range\. It can't be null\.<br />|


