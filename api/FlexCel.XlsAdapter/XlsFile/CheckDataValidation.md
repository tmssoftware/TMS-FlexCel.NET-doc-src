---
uid: XlsFile.CheckDataValidation
description: XlsFile.CheckDataValidation
---

# XlsFile\.CheckDataValidation Method

## Overloads

* [XlsFile\.CheckDataValidation\(Int32, Int32\)](#xlsfilecheckdatavalidationint32-int32)
* [XlsFile\.CheckDataValidation\(Int32, Int32, Object, Boolean\)](#xlsfilecheckdatavalidationint32-int32-object-boolean)

# XlsFile\.CheckDataValidation\(Int32, Int32\)
Checks if the data in the cells where the data validation applies conforms to the data validation specifications\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a>[] CheckDataValidation(Int32 index, Int32 maxErrors)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Position in the list of data validations\. \(1 based\)|
||**maxErrors**|Int32|The maximum number of errors reported by this method\. To avoid getting a too big list, set it to a number like 100\. If set to 0 or a negative number, the full list of errors will be returned, which can be very big\.|


## Returns

An array with the first maxErrors cells that do not conform to the data validation\. And empty array if all the cells conform\.

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.CheckDataValidation\(Int32, Int32, Object, Boolean\)
Returns \-1 if the value complies with all the data validations at the cell in row, col, or the position of the data validation that causes the error if the value is not valid\. The position returned is 1 based, and you can use  [ExcelFile.GetDataValidationInfo](../../FlexCel.Core/ExcelFile/GetDataValidationInfo.md) to get all information of the data validation\.


When the parameter setIsValid is true and the data is valid, then this will also set the cell to value\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 CheckDataValidation(Int32 row, Int32 col, Object value, Boolean setIfValid)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row for the cell where we would like to enter the value\. \(1 based\)|
||**col**|Int32|Column for the cell where we would like to enter the value\. \(1 based\)|
||**value**|Object|Value that we want to check if valid\.|
||**setIfValid**|Boolean|When true, the we will also set the cell value if the condition is valid\. When false,  we will only check if the value is valid, but keep the old value on the cell\.|


## Returns

\-1 if the value is valid for the cell according with the data validations on it, the position of the data validation causing the error otherwise\. The position returned is 1 based, and you can use  [ExcelFile.GetDataValidationInfo](../../FlexCel.Core/ExcelFile/GetDataValidationInfo.md) to get all information of the data validation\.

## Examples

To set a value in a cell if valid, and if not show the error associated to this data validation, you could use code like:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">sourceFileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ActiveSheetByName</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Sheet With Data"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    //We will try to enter the number 11 at cell (row, col).</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> dv</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CheckDataValidation</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">11</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">dv</span><span style="color:#000000;--shiki-dark:#D4D4D4"> > </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#008000;--shiki-dark:#6A9955">//There was an error. The cell value is not modified</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        TDataValidationInfo</span><span style="color:#001080;--shiki-dark:#9CDCFE"> dvInfo</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetDataValidationInfo</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">dv</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">        LogMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">dvInfo</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ErrorBoxText</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

