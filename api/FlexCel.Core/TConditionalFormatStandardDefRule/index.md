---
uid: TConditionalFormatStandardDefRule
description: TConditionalFormatStandardDefRule
---

# TConditionalFormatStandardDefRule Class

A conditional format rule which modifies the cell format \(color, font, etc\)\. This is different from other rules as databars or iconsets\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TConditionalFormatStandardDefRule: <a href="../TConditionalFormatRule/index.md">TConditionalFormatRule</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TConditional&#8203;Format&#8203;Standard&#8203;DefRule](TConditionalFormatStandardDefRule.md)|Creates a new instance of TConditional&#8203;Format&#8203;Standard&#8203;DefRule, with the corresponding Format definition\.<br />|


## Methods

|Name|Description|
|---|---|
|[CheckIsValid](CheckIsValid.md)|Checks if the rule is valid\. This check will be applied automatically when you try to add a conditional format to a sheet, so there is no need to call this method directly\. But you can use it to know if a conditional format will be rejected when you try to  add it\.<br />|
|[Clone](Clone.md)|Returns a deep copy of the object\.<br />|
|[Equals](Equals.md)|Returns true if this object is equal to obj\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[FormatDef](FormatDef.md)|Format to apply when the rule evaluates to true\.<br />|


