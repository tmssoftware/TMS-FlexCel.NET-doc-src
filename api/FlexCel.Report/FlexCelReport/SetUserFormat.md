---
uid: FlexCelReport.SetUserFormat
description: FlexCelReport.SetUserFormat
---

# FlexCelReport\.SetUserFormat Method

Adds a new user defined format to be used with the report\.
For information on how to create the user format function, see [TFlexCelUserFormat](../TFlexCelUserFormat/index.md)

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void SetUserFormat(String name, <a href="../TFlexCelUserFormat/index.md">TFlexCelUserFormat</a> formatImplementation)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name that the format will have on the report\. Case insensitive\.|
||**formatImplementation**|[TFlexCelUserFormat](../TFlexCelUserFormat/index.md)|An implementation of the user format\.|


## Examples

You can define a format "MFMT" on the following way:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    MyUserFormat</span><span style="color:#001080;--shiki-dark:#9CDCFE"> myFormatImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MyUserFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(); </span><span style="color:#008000;--shiki-dark:#6A9955">//The MyUserFormat class implements an user defined format.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetUserFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"MFMT"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">myFormatImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//The name used in Excel will be =MFMT().</span></span>
<span class="line"></span></code></pre>

Then, if you define the format in the config sheet, you can use it inside \<\#format cell> tags\.
Note that the name is case insensitive, so both "MFMT" and "mfmt" refer to the same format\.


## See also

* [FlexCelReport](../FlexCelReport/index.md)

