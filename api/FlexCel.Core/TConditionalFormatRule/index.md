---
uid: TConditionalFormatRule
description: TConditionalFormatRule
---

# TConditionalFormatRule Class

A rule specifying a conditional format\. You cannot create instances of this class, only of their children\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TConditionalFormatRule</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TConditional&#8203;Format&#8203;Rule](TConditionalFormatRule.md)|Creates a new instance of TConditional&#8203;Format&#8203;Rule, with the corresponding Format definition\.<br />|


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
|[Kind](Kind.md)|Defines which kind of conditional rule this object contains\. FormatDef will contain a subclass that must match the kind here\.<br />|
|[Priority](Priority.md)|Priority for the rule\. 1 means the highest priority and higher number mean that the rule will be evaluated later\.<br />Note that priorities of all conditional rules **must be unique on the sheet**\. If you specify a duplicated priority, all other priorities might be shifted when you save the file so they keep being unique\.<br />|
|[StopIfTrue](StopIfTrue.md)|When true, rules after this one will not evaluate if this one applies\. Only Applies to Excel 2007 or newer, and it doesn't apply to DataBars, IconSets or ColorScales\.<br />|


