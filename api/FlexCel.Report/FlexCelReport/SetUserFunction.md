---
uid: FlexCelReport.SetUserFunction
description: FlexCelReport.SetUserFunction
---

# FlexCelReport\.SetUserFunction Method

Adds a new user defined function to be used with the report\.
For information on how to create the user function, see [TFlexCelUserFunction](../TFlexCelUserFunction/index.md)

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public void SetUserFunction(String name, <a href="../TFlexCelUserFunction/index.md">TFlexCelUserFunction</a> functionImplementation)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name that the function will have on the report\. Case insensitive\.|
||**functionImplementation**|[TFlexCelUserFunction](../TFlexCelUserFunction/index.md)|An implementation of the user function\.|


## Examples

You can define a function "MF" on the following way:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    MyUserFunction</span><span style="color:#001080;--shiki-dark:#9CDCFE"> myFuncImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MyUserFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4">(); </span><span style="color:#008000;--shiki-dark:#6A9955">//The MyUserFunction class implements an user defined function.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetUserFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"MF"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">myFuncImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//The name used in Excel will be =MF().</span></span>
<span class="line"></span></code></pre>

Then, if you write \<\#MF\(param1, param2\.\.\. paramn\)> on a cell, the function will be called and the result shown\.
Note that the name is case insensitive, so both "MF" and "mf" refer to the same function\.


## See also

* [FlexCelReport](../FlexCelReport/index.md)

