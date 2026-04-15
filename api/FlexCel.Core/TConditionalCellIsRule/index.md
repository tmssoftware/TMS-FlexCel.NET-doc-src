---
uid: TConditionalCellIsRule
description: TConditionalCellIsRule
---

# TConditionalCellIsRule Class

A conditional format rule specified by the value on a cell \(less than, equal, etc\)\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TConditionalCellIsRule: <a href="../TConditionalFormatStandardDefRule/index.md">TConditionalFormatStandardDefRule</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TConditional&#8203;Cell&#8203;IsRule](TConditionalCellIsRule.md)|Creates a new instance of TConditional&#8203;Cell&#8203;IsRule\.&#8203;<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true if this object is equal to obj\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[ConditionType](ConditionType.md)|Condition to apply for the rule\.<br />|
|[Formula1](Formula1.md)|The first formula to be evaluated\. When the condition needs only one parameter \(for example when condition is "Equal"\) this is the only formula that is used\.<br /><br />Note that with **relative** references, we always consider "A1" to be the cell where the format is\. This means that the formula: "=$A$1 \+ A1" when evaluated in Cell B8, will read "=$A$1 \+ B8"\. To provide a negative offset, you need to wrap the formula\.<br />For example "=A1048575" will evaluate to B7 when evaluated in B8\.<br />|
|[Formula2](Formula2.md)|The second formula to be evaluated\. Note that this formula is only used if the condition needs more than one parameter \(for example when condition is "Between"\)\.<br />If using a condition with only one parameter, you can leave this formula to null\.<br /><br />Note that with **relative** references, we always consider "A1" to be the cell where the format is\. This means that the formula: "=$A$1 \+ A1" when evaluated in Cell B8, will read "=$A$1 \+ B8"\. To provide a negative offset, you need to wrap the formula\.<br />For example "=A1048575" will evaluate to B7 when evaluated in B8\.<br />|


