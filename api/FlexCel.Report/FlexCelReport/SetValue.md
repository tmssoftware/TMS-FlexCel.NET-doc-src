---
uid: FlexCelReport.SetValue
description: FlexCelReport.SetValue
---

# FlexCelReport\.SetValue Method

Sets a variable for the report\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void SetValue(String name, Object value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name of the variable to set\. Case insensitive\.|
||**value**|Object|Value of the variable\.|


## Examples

You can define a variable "CurrentDate" on the following way:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"CurrentDate"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">DateTime</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Now</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>

Then, if you write \<\#CurrentDate> on a cell, the date will be shown\.
Note that the name is case insensitive, so both "CURRENTDATE" and "currentdate" refer to the same variable\.


## See also

* [FlexCelReport](../FlexCelReport/index.md)

