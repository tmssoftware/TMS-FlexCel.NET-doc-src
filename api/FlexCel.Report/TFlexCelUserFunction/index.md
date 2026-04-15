---
uid: TFlexCelUserFunction
description: TFlexCelUserFunction
---

# TFlexCelUserFunction Class

A class used to define a FlexCel user function, that you can call from a report\.


## Remarks

To Create a User function:
1. Create a new class derived from TFlexCelUserFunction\.
2. Override the method [Evaluate](Evaluate.md)\.
3. Add the new user function to the report using [FlexCelReport.SetUserFunction](../FlexCelReport/SetUserFunction.md)\.




## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract class TFlexCelUserFunction</code></pre>

## Methods

|Name|Description|
|---|---|
|[Evaluate](Evaluate.md)|Override this method on a derived class to implement your own defined function\.<br />|


## Examples

To define a user function that returns "One" for param = 1; "Two" for param = 2 and "Unknown" on any other case: 1\) Define the class:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MyUserFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4"> : </span><span style="color:#267F99;--shiki-dark:#4EC9B0">TFlexCelUserFunction</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> override</span><span style="color:#0000FF;--shiki-dark:#569CD6"> object</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Evaluate</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">object</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4"> || </span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Length</span><span style="color:#000000;--shiki-dark:#D4D4D4"> != </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                throw</span><span style="color:#0000FF;--shiki-dark:#569CD6"> new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> ArgumentException</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Invalid number of parameters for user defined function </span><span style="color:#EE0000;--shiki-dark:#D7BA7D">\"</span><span style="color:#A31515;--shiki-dark:#CE9178">MyUserFunction</span><span style="color:#EE0000;--shiki-dark:#D7BA7D">\"</span><span style="color:#A31515;--shiki-dark:#CE9178">"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> p</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Convert</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToInt32</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">]);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            switch</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">p</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                case</span><span style="color:#098658;--shiki-dark:#B5CEA8"> 1</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#AF00DB;--shiki-dark:#C586C0">return</span><span style="color:#A31515;--shiki-dark:#CE9178"> "One"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                case</span><span style="color:#098658;--shiki-dark:#B5CEA8"> 2</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#AF00DB;--shiki-dark:#C586C0">return</span><span style="color:#A31515;--shiki-dark:#CE9178"> "Two"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            return</span><span style="color:#A31515;--shiki-dark:#CE9178"> "Unknown"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>

2\) Add the function to the report\.


<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    MyUserFunction</span><span style="color:#001080;--shiki-dark:#9CDCFE"> myFuncImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MyUserFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4">(); </span><span style="color:#008000;--shiki-dark:#6A9955">//The MyUserFunction class implements an user defined function.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetUserFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"MF"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">myFuncImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//The name used in Excel will be =MF().</span></span>
<span class="line"></span></code></pre>

3\) Now, you can write "\<\#MF\(1\)>" on a template, and it will be replaced by "One"\.


