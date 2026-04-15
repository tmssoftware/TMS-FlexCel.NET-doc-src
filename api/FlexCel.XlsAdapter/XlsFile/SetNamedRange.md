---
uid: XlsFile.SetNamedRange
description: XlsFile.SetNamedRange
---

# XlsFile\.SetNamedRange Method

## Overloads

* [XlsFile\.SetNamedRange\(TXlsNamedRange\)](#xlsfilesetnamedrangetxlsnamedrange)
* [XlsFile\.SetNamedRange\(Int32, TXlsNamedRange\)](#xlsfilesetnamedrangeint32-txlsnamedrange)

# XlsFile\.SetNamedRange\(TXlsNamedRange\)
Modifies or adds a Named Range\. If the named range exists, it will be modified, else it will be added\.
If the range is not user defined \(like "Print\_Area"\) it will have a one\-char name, and the value is on the enum [InternalNameRange](../../FlexCel.Core/InternalNameRange.md) Look at the example for more information\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 SetNamedRange(<a href="../../FlexCel.Core/TXlsNamedRange/index.md">TXlsNamedRange</a> rangeData)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**rangeData**|[TXlsNamedRange](../../FlexCel.Core/TXlsNamedRange/index.md)|Data of the named range\. You don't need to specify the RPN Array\.|


## Returns

The name index of the inserted or modified range \(1 based\)\.

## Examples

This will create a range for repeating the first 2 columns and rows on each printed page \(on sheet 1\):

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetNamedRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TXlsNamedRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">TXlsNamedRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetInternalName</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">InternalNameRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Print_Titles</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#001080;--shiki-dark:#9CDCFE">SheetIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"=1:2,A:B"</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span></code></pre>

Note that in this example in particular \(Print\_Titles\), the range has to have full rows/columns, as this is what Excel expects\.
You should also use "A:B" notation instead of the full "A1:B65536" name, so it will work in Excel 2007 too\.


## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetNamedRange\(Int32, TXlsNamedRange\)
Modifies a Named Range in the specified position\. You could normally use [ExcelFile.SetNamedRange\(TXlsNamedRange\)](../../FlexCel.Core/ExcelFile/SetNamedRange.md#excelfilesetnamedrangetxlsnamedrange) to do this, but if you want to modify the name of the named range, then you need to use this overloaded version\. [ExcelFile.SetNamedRange\(TXlsNamedRange\)](../../FlexCel.Core/ExcelFile/SetNamedRange.md#excelfilesetnamedrangetxlsnamedrange) would add a new range instead of modifying the existing one if you change the name\.
Look at the example for more information on how to use it\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetNamedRange(Int32 index, <a href="../../FlexCel.Core/TXlsNamedRange/index.md">TXlsNamedRange</a> rangeData)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the named range we are trying to modify\.|
||**rangeData**|[TXlsNamedRange](../../FlexCel.Core/TXlsNamedRange/index.md)|Data of the named range\. You don't need to specify the RPN Array\.|


## Examples

This will modify the name of the named range "MyName":

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> nameIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">FindNamedRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"MyName"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">);  </span><span style="color:#008000;--shiki-dark:#6A9955">//Find the name index from the name.</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    TXlsNamedRange</span><span style="color:#001080;--shiki-dark:#9CDCFE"> range</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetNamedRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">nameIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Load the name definition for the name index.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    range</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"MyNewName"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;  </span><span style="color:#008000;--shiki-dark:#6A9955">//Modify the name definition.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetNamedRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">nameIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">range</span><span style="color:#000000;--shiki-dark:#D4D4D4">);  </span><span style="color:#008000;--shiki-dark:#6A9955">//Set the new name definition into the file.</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

