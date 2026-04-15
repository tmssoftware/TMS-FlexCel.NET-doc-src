---
uid: DurationImpl.Calc
description: DurationImpl.Calc
---

# DurationImpl\.Calc Method

Duration/MDuration implementation\. You can call this method on its own\.


## Syntax

**Namespace:** [FlexCel.AddinFunctions](../index.md)

<pre><code class="lang-cs hljs">public static Object Calc(Boolean Modified, DateTime SettlementDate, DateTime MaturityDate, Double CouponRate, Double Yield, Double Frequency, <a href="../TDayCountBasis.md">TDayCountBasis</a> Basis)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Modified**|Boolean|If true, we return MDuration, if not, Duration\.|
||**SettlementDate**|DateTime|See Excel\.|
||**MaturityDate**|DateTime|See Excel\.|
||**CouponRate**|Double|See Excel\.|
||**Yield**|Double|See Excel\.|
||**Frequency**|Double|See Excel\.|
||**Basis**|[TDayCountBasis](../TDayCountBasis.md)|See Excel\.|


## See also

* [DurationImpl](../DurationImpl/index.md)

