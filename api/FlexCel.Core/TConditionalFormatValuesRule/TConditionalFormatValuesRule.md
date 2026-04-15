---
uid: TConditionalFormatValuesRule.TConditionalFormatValuesRule
description: TConditionalFormatValuesRule.TConditionalFormatValuesRule
---

# TConditionalFormatValuesRule\.TConditionalFormatValuesRule Constructor

Creates a new instance of TConditionalFormatValuesRule\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">protected TConditionalFormatValuesRule(<a href="../TConditionalFormatKind.md">TConditionalFormatKind</a> aKind, Int32 aPriority, Boolean aStopIfTrue, String aFormula)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aKind**|[TConditional&#8203;Format&#8203;Kind](../TConditionalFormatKind.md)|Kind of conditional rule this instance contains\.|
||**aPriority**|Int32|Priority of the rule\. 1 means highest priority, and rules with higher numbers will be evaluated later\.|
||**aStopIfTrue**|Boolean|See [TConditionalFormatRule.StopIfTrue](../TConditionalFormatRule/StopIfTrue.md)|
||**aFormula**|String|See [Formula](Formula.md)|


## See also

* [TConditionalFormatValuesRule](../TConditionalFormatValuesRule/index.md)

