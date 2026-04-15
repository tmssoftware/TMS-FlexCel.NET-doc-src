---
uid: TFlexCelUserFormat
description: TFlexCelUserFormat
---

# TFlexCelUserFormat Class

A class used to define a cell format in code, that you can call from a report\.


## Remarks

To Create a User format:
1. Create a new class derived from TFlexCelUserFormat\.
2. Override the method [Evaluate](Evaluate.md)\.
3. Add the new user format to the report using [FlexCelReport.SetUserFormat](../FlexCelReport/SetUserFormat.md)\.




## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public abstract class TFlexCelUserFormat</code></pre>

## Methods

|Name|Description|
|---|---|
|[Evaluate](Evaluate.md)|Override this method on a derived class to implement your own defined function\.<br />|


## Examples

To define a user format that will format the cell according to the first parameter you pass to the function, you would: 1\) Define the class:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MyUserFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4"> : </span><span style="color:#267F99;--shiki-dark:#4EC9B0">TFlexCelUserFormat</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> override</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TFlxPartialFormat</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Evaluate</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">ExcelFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">TXlsCellRange</span><span style="color:#001080;--shiki-dark:#9CDCFE"> range</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">object</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4"> || </span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Length</span><span style="color:#000000;--shiki-dark:#D4D4D4"> > </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                throw</span><span style="color:#0000FF;--shiki-dark:#569CD6"> new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> ArgumentException</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Invalid number of parameters for user defined format </span><span style="color:#EE0000;--shiki-dark:#D7BA7D">\"</span><span style="color:#A31515;--shiki-dark:#CE9178">MyUserFormat</span><span style="color:#EE0000;--shiki-dark:#D7BA7D">\"</span><span style="color:#A31515;--shiki-dark:#CE9178">"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> color</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Convert</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToInt32</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">parameters</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">]);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">            TFlxFormat</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Format</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">GetDefaultFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            Format</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FillPattern</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FgColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TExcelColor</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">FromArgb</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">color</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            Format</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FillPattern</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BgColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TExcelColor</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Automatic</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            Format</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FillPattern</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Pattern</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TFlxPatternStyle</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Solid</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">            TFlxApplyFormat</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Apply</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TFlxApplyFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            Apply</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FillPattern</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetAllMembers</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            return</span><span style="color:#0000FF;--shiki-dark:#569CD6"> new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TFlxPartialFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Format</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Apply</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">false</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>

2\) Add the function to the report\.


<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    MyUserFormat</span><span style="color:#001080;--shiki-dark:#9CDCFE"> myFormatImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MyUserFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(); </span><span style="color:#008000;--shiki-dark:#6A9955">//The MyUserFormat class implements an user defined format.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    flexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetUserFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"MFMT"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">myFormatImpl</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//The name used in Excel will be =MFMT().</span></span>
<span class="line"></span></code></pre>

3\) Now, you can write "\<\#format cell\(MFMT;255\)>" on a cell in the template, and it will painted blue\.


