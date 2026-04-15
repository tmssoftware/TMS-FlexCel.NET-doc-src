---
uid: TConditionalFormatStandardDefRule.TConditionalFormatStandardDefRule
description: TConditionalFormatStandardDefRule.TConditionalFormatStandardDefRule
---

# TConditionalFormatStandardDefRule\.TConditionalFormatStandardDefRule Constructor

Creates a new instance of TConditionalFormatStandardDefRule, with the corresponding Format definition\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected TConditionalFormatStandardDefRule(<a href="../TConditionalFormatKind.md">TConditionalFormatKind</a> aKind, Int32 aPriority, Boolean aStopIfTrue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aKind**|[TConditional&#8203;Format&#8203;Kind](../TConditionalFormatKind.md)|Kind of conditional rule this instance contains\.|
||**aPriority**|Int32|Priority of the rule\. 1 means highest priority, and rules with higher numbers will be evaluated later\.<br />Note that priorities must be unique on the sheet\. If you specify a duplicated priority, all other priorities might be shifted when you save the file so they keep being unique\.|
||**aStopIfTrue**|Boolean|Only valid on Excel 2007 or newer, and it doesn't apply to DataBars, IconSets or ColorScales\.<br />If true, no more conditional format rules after this one will be applied if this rule applies\.|


## See also

* [TConditionalFormatStandardDefRule](../TConditionalFormatStandardDefRule/index.md)

