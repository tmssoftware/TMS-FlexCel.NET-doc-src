---
uid: TConditionalBaseTextRule.TConditionalBaseTextRule
description: TConditionalBaseTextRule.TConditionalBaseTextRule
---

# TConditionalBaseTextRule\.TConditionalBaseTextRule Constructor

Creates a new instance of TConditionalBaseTextRule\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected TConditionalBaseTextRule(<a href="../TConditionalFormatKind.md">TConditionalFormatKind</a> aKind, Int32 aPriority, Boolean aStopIfTrue, String aText)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aKind**|[TConditional&#8203;Format&#8203;Kind](../TConditionalFormatKind.md)|Type of text used by the rule\.|
||**aPriority**|Int32|Priority of the rule\. 1 means highest priority, and rules with higher numbers will be evaluated later\.|
||**aStopIfTrue**|Boolean|See [TConditionalFormatRule.StopIfTrue](../TConditionalFormatRule/StopIfTrue.md)|
||**aText**|String|Text to search for\. If it starts with "=" it will be considered a formula\.|


## See also

* [TConditionalBaseTextRule](../TConditionalBaseTextRule/index.md)

