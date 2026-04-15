---
uid: TConditionalFormatValuesRule
description: TConditionalFormatValuesRule
---

# TConditionalFormatValuesRule Class

An abstract class which has common properties for a Databars, IconSet or ColorScale rule\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TConditionalFormatValuesRule: <a href="../TConditionalFormatRule/index.md">TConditionalFormatRule</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TConditional&#8203;Format&#8203;Values&#8203;Rule](TConditionalFormatValuesRule.md)|Creates a new instance of TConditional&#8203;Format&#8203;Values&#8203;Rule\.&#8203;<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true if this object is equal to obj\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[Formula](Formula.md)|The formula to be evaluated\. The conditional format will be displayed when it evaluates to true or a non zero value\.<br />If the formula equals to 0 or false, the conditional format won't be shown\. Note that from Excel you can't set a formula, it will always be empty for databars, iconsets or colorscales\. But if you set a formula in the xlsx file, it will be  used by Excel and preserved when saved, even if Excel won't display it\.<br /><br />Note that with **relative** references, we always consider "A1" to be the cell where the format is\. This means that the formula: "=$A$1 \+ A1" when evaluated in Cell B8, will read "=$A$1 \+ B8"\. To provide a negative offset, you need to wrap the formula\.<br />For example "=A1048575" will evaluate to B7 when evaluated in B8\.<br />|


