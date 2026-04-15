---
uid: ExcelFile.SaveForHashing
description: ExcelFile.SaveForHashing
---

# ExcelFile\.SaveForHashing Method

## Overloads

* [ExcelFile\.SaveForHashing\(Stream\)](#excelfilesaveforhashingstream)
* [ExcelFile\.SaveForHashing\(Stream, TExcludedRecords\)](#excelfilesaveforhashingstream-texcludedrecords)

# ExcelFile\.SaveForHashing\(Stream\)
This method will save the file in a format that will remain the same if the file is not modified\. Normal xls files contain TimeStamp fields that might be modified when the file is downloaded or just copied\.

While you will not be able to load the file saved, you might use this method to create a hash of a file and compare it to others to know if something changed\.



This overload will not save cell selections or the active sheet, and it is equivalent to calling [SaveForHashing\(Stream, TExcludedRecords\)](SaveForHashing.md#excelfilesaveforhashingstream-texcludedrecords) with the excludedRecords parameter set to TExcludedRecords\.All\. Use [SaveForHashing\(Stream, TExcludedRecords\)](SaveForHashing.md#excelfilesaveforhashingstream-texcludedrecords) for more control on which records to exclude\.


## Remarks

This method will not save the file in any readable format, and **the file format might change between FlexCel versions\.** The only thing it guarantees is that the hashes for 2 identical xls files will be the same, for the same FlexCel version\. Once you upgrade version, hashes might have to be rebuilt\.


Also note that this method is useful to detect changes when the file is not edited in Excel\. If you open the file in Excel and save it again, Excel will change a lot of reserved bits, and the files will be too different for this method to have the same hashes\. This is only to detect changes when copying or downloading an xls file\. If you want to compare just cell contents, you might compare the files saved as CSV\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SaveForHashing(Stream aStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where the file will be saved\. You will probably want to hash this stream to store the corresponding hash\.|


## Examples

The following method will calculate the hash for an existing file:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> byte</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetHash</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> hasher</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Security</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Cryptography</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SHA256</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Create</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">MemoryStream</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ms</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MemoryStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SaveForHashing</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Save the file in a format without timestamps </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">                                        //or other data that might change from save to save.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">                                        //Note that the saved file is invalid, but we only care about its hash.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Position</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                return</span><span style="color:#001080;--shiki-dark:#9CDCFE"> hasher</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ComputeHash</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Compute the hash of the file.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SaveForHashing\(Stream, TExcludedRecords\)
This method will save the file in a format that will remain the same if the file is not modified\. Normal xls files contain TimeStamp fields that might be modified when the file is downloaded or just copied\.

While you will not be able to load the file saved, you might use this method to create a hash of a file and compare it to others to know if something changed\.


## Remarks

This method will not save the file in any readable format, and **the file format might change between FlexCel versions\.** The only thing it guarantees is that the hashes for 2 identical xls files will be the same, for the same FlexCel version\. Once you upgrade version, hashes might have to be rebuilt\.


Also note that this method is useful to detect changes when the file is not edited in Excel\. If you open the file in Excel and save it again, Excel will change a lot of reserved bits, and the files will be too different for this method to have the same hashes\. This is only to detect changes when copying or downloading an xls file\. If you want to compare just cell contents, you might compare the files saved as CSV\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SaveForHashing(Stream aStream, <a href="../TExcludedRecords.md">TExcludedRecords</a> excludedRecords)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aStream**|Stream|Stream where the file will be saved\. You will probably want to hash this stream to store the corresponding hash\.|
||**excludedRecords**|[TExcludedRecords](../TExcludedRecords.md)|A list with all the records you don't wish to include in the saved file \(like for example cell selection\)\. You will normally will want to  specify **TExcludedRecords\.All** here, but you can OR different members of the TExcludedRecords enumerations for more control on what is saved\.|


## Examples

The following method will calculate the hash for an existing file:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> byte</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetHash</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> hasher</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Security</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Cryptography</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SHA256</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Create</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">MemoryStream</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ms</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MemoryStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SaveForHashing</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Save the file in a format without timestamps </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">                                        //or other data that might change from save to save.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">                                        //Note that the saved file is invalid, but we only care about its hash.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Position</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                return</span><span style="color:#001080;--shiki-dark:#9CDCFE"> hasher</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ComputeHash</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Compute the hash of the file.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

