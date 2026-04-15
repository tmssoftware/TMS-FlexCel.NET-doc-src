---
uid: TRTFRun.Equality
description: TRTFRun.Equality
---

# TRTFRun\.Equality Operator

Determines whether two TRTFRun instances are equal\. To be considered equal, they must have the same text **and** the same formatting\. That is, fontindex and firstchar must be equal\.


## Remarks

Note that 2 TRTFRuns of different files might be equal but refer to different formatting, because  FontIndex might point to different fonts\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Boolean op_Equality(<a href="../TRTFRun/index.md">TRTFRun</a> b1, <a href="../TRTFRun/index.md">TRTFRun</a> b2)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**b1**|[TRTFRun](../TRTFRun/index.md)|First TRTFRun instance to compare\.|
||**b2**|[TRTFRun](../TRTFRun/index.md)|Second TRTFRun instance to compare\.|


## Returns

true if both objects have the same text and the same formatting\.

## See also

* [TRTFRun](../TRTFRun/index.md)

