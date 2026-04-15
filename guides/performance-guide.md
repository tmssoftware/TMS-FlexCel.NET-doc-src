---
uid: PerformanceGuide
---

# FlexCel Performance Guide

## Introduction

Performance is a complex but very important characteristic of any application. One of our design goals with FlexCel is to be as fast as possible, and we are always finding ways to improve a little the performance from version to version. The idea is that for most of the cases, FlexCel should be “fast enough” and you shouldn’t have to care about performance when using it, as we took care of it for you. But for cases where you need the absolute maximum of performance, you can help FlexCel perform better by writing code that uses it in an optimal way. To know how to code for maximum performance, you need to understand how FlexCel works from a performance viewpoint, and that’s what this document is about.

> [!Warning]
> 
> Before doing anything else, let us make this clear: **Don’t over optimize**. In many cases code clarity and performance are not compatible goals and the more performing the code, the more difficult it is to maintain, change, or adapt. In most cases FlexCel is incredibly fast, and you shouldn’t have to depend on dirty tricks to create or read files instantly.


## Memory

If there is one thing that can make your applications slower, that thing is using too much memory and starting paging to disk. And sadly, because of the way Excel files are created, and also because of how a spreadsheet works, FlexCel needs to keep the full spreadsheet loaded in memory.

Even when in many cases we use Excel files as databases they aren’t. It is impossible to randomly read or write cells from an xls/xlsx file, and due to the way formulas work, a single change in a cell might affect the full file. For example, imagine that we have a spreadsheet with cell A1 = 1, and in the second sheet, Sheet2!E4 has the formula “=Sheet1!A1 + 1” When we change the value at cell A1 from 1 to 2 we need to change the formula result in Sheet2!E4 from 2 to 3. Also, if we insert a row before A1, we will need to change the cell Sheet2!E4 from “= Sheet1!A1 + 1” to “=Sheet1!A2 + 1”. This makes it very difficult to work with just a part of the file in memory, and neither we nor Excel do it. We both load the full file into memory and do all of our work there.

The main issue with running out of memory is that performance degradation is not linear. That is, you might use 1 second to write a million cells, but 1 minute to write 2 million, and 1 hour to write 3 million. This is one of the reasons we don’t normally quote silly benchmark numbers like “n cells written per second”; they are meaningless. If you take n seconds to write m cells, it doesn’t mean that to write 2\*m cells you will need 2\*n seconds. Performance degrades exponentially when you run out of memory.

So we make a lot of effort to try to not use too much memory, for example, repeated strings in cells will be stored only once in memory, or cell styles will be shared between many cells. But no matter what, we are a fully managed .NET library, and we can’t escape the limitations of the platform. .NET applications do use a lot of memory, and the Garbage Collector might not release everything you need either. This is not necessarily a bad thing, using the memory you have is good not bad, but for huge files it can become problematic.

There are 2 ways you can get around the memory problem: using FlexCel in “Virtual Mode”, or going to 64-bits. We will expand on this in the sections below.

> [!Warning]
> 
> Before continuing, we would like to give one last warning about memory.
> 
> Measuring memory consumption can be very complex, especially in .NET. You need to measure how many objects you have in Generations 0, 1 and 2, you need to distinguish between private and public bytes, and you need a memory measurement tool. Task manager isn’t such tool.


### Virtual Mode

Sometimes you don’t really need all the complexity that a spreadsheet allows; you just want to read values from cells or dump a big database into a file. In those cases, it might not make sense to have the full file into memory, you could read a cell value, load it in your application, and discard the value as the file is being loaded. There is no need to wait until the entire file has been read to discard all the cells.

For this, FlexCel provides what we know as “Virtual Mode”, a special mode where cells are read on demand. Not all features are supported in this mode, but normally for the huge files where Virtual mode makes sense, those features aren’t needed either.

The normal way you open a file is as follows:

<img alt = "normal mode model" src = "../images/normal-mode-model.svg" width = "1707" height = "467"/>

You call [ExcelFile.Open](~/api/FlexCel.Core/ExcelFile/Open.md), and FlexCel reads the file and loads it into memory.

In virtual mode, it works as follows:

<img alt = "virtual mode model" src = "../images/virtual-mode-model.svg" width = "1707" height = "777"/>

You call [ExcelFile.Open](~/api/FlexCel.Core/ExcelFile/Open.md), and the file is read. But for every cell read, the [VirtualCellRead](~/api/FlexCel.Core/ExcelFile//VirtualCellRead.md) event is called, and the cell is not loaded into the memory model. You will end up with an ExcelFile object that has no cells (but has charts, drawings, comments, etc.).Cells can be used by your application as they are being read. You can get the rest of the things (comments, merged cells, etc.) from the memory model after the file has been opened.

There is a simple example on how to use virtual mode in the [ExcelFile.VirtualMode](~/api/FlexCel.Core/ExcelFile/VirtualMode.md) documentation. A more complete example is at the [Virtual Mode](xref:Virtual_Mode-CSharp_/_Desktop_/_10.API) api demo.

### 64-bits

Sometimes, if you have a memory problem and the application runs server-side, the cheapest solution might be to install more memory in the server. But in 32-bit mode, no matter how much memory you have, FlexCel will never use more than 2 Gb.

If you want to use more memory than that you should use FlexCel in 64-bit mode. Note that FlexCel.dll is compiled as “Any CPU”, and that means that it will work in 32-bit mode if your application is compiled as a 32-bit application and 64-bit mode if it is compiled as 64-bit. You don’t need a different assembly.

But we should go into warning mode again:

> [!Warning]
> 
>  **Going 64-bits might not only not improve performance, it might decrease it**. In our tests in a 4Gb machine, 64-bit version is consistently slower than the 32-bit one (both versions running in a 64-bit Operating System).


It kind of makes sense, since by going 64-bits now every pointer is 8 bytes instead of 4, so there is a lot of memory used in those bigger pointers, that are mostly 0 anyway. For 64-bit to improve things, you need a lot of memory installed.

By the way, .NET 4.0 is much better than 3.5 in our tests for 64-bits, getting almost the speed of 32-bits, while in 3.5 64-bit is really bad. So if you are thinking about going 64-bit, consider at least .NET 4.0.

## Server side

One of the most common uses for FlexCel is server-side. You install an app using FlexCel on a server, preferably with lots of cores, and people access it through a web page or web service.

If your CPU has 32 cores and life was perfect, opening 32 files in 32 parallel threads would take the same time as opening one file. But, life isn't perfect, and you might see noticeable performance degradation when opening many files in parallel.

FlexCel itself doesn't have any locks or shared memory when opening files, so all threads should be independent in theory. But still, you will see the degradation as the number of threads increases. There are multiple reasons for this: One is that the server might have 32 cores, but it still has one memory and one SSD, and all threads have to compete for memory. Also, the CPU might throttle the speed when using too many cores to keep it thermally safe.

But once again, the main problem is memory. Or, more precisely, memory allocations. The problem is worse when opening files because, in that stage, FlexCel allocates a lot of memory as it reads and creates an in-memory model of the file. 

The garbage collector for .NET apps is optimized for client-side use. It tries to minimize latency, not the total time used. For client applications, this is what you want, but for a server, configuring the GC to be Server-GC can improve the throughput a lot.

You can get information on Server-GC here:
https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/workstation-server-gc
https://devblogs.microsoft.com/premier-developer/understanding-different-gc-modes-with-concurrency-visualizer/

To make your application use Server-GC, you can add the following lines to the csproj:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">PropertyGroup</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">ServerGarbageCollection</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">true</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">ServerGarbageCollection</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">PropertyGroup</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"></span></code></pre>


then you can add the following line to your app to verify that you are really using Server-GC (it can be tricky to get it working):

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">GCSettings</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">IsServerGC</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>


Server-GC can make a big difference in a server serving lots of requests in parallel. 

> [!Note]
> 
> Another way to attack the multithreading problems is to use multiple processes, one per user, instead of multiple threads. If you chose this option, make sure to use workstation-GC, since there will be a single thread in each process.




## Loops

### Don’t fear loops

From time to time we get emails from people migrating from OLE Automation solutions, asking us for a way to load all values into an array, and then write the full array into FlexCel in one single method call.

This is because in OLE Automation, one of the “performance tips” is to do exactly that. Set the cell values into an array, and then copy that array into Excel. But this is because **in OLE Automation** **method calls are very expensive**.

And this concept is worth expanding: Excel itself isn’t slow; it is coded in optimized C/C++ by some of the best coders in the world. So how is it possible that third-party libraries written in high-level languages like FlexCel can be so much faster? This is in part because Excel is optimized for interactive use, but more important, because while Excel itself is fast, calling Excel from OLE Automation is not.

So any good OLE Automation programmer knows that to maximize the speed, he needs to minimize the Excel calls. The more you can do in a single call the better, and if you can set a thousand cells in one call that is much better than doing a thousand calls setting each value individually.

But **FlexCel is not OLE Automation and the rules that apply are different.** In our case, if you were to fill an array with values so you can pass them to FlexCel, it would actually be slower. You would use the double of memory since you need to have the cells both in the array and in FlexCel, you would lose time filling the array, and when you finally call the imaginary “ExcelFile.SetRangeOfValues(array)” method it would loop over all the array and cells to copy them from the Array to FlexCel since that is the only way to do it.

So just lopping and filling in FlexCel directly is faster; filling an array before setting the values only would add overhead.

### Beware of the ending condition in “for” loops in C\#

When you are coding in C\#, you need to be aware that the ending condition of the loops is called for every iteration. So in the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#000000;--shiki-dark:#D4D4D4"> i = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">; i &#x3C; </span><span style="color:#795E26;--shiki-dark:#DCDCAA">VeryExpensiveFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4">(); i++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">    DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>


**VeryExpensiveFunction() is called for every time DoSomething() is called**.

This can be from a non-issue when VeryExpensiveFunction isn’t too expensive (for example it is List.Count) to a disaster if VeryExpensiveFunction is actually expensive and the iteration runs for millions of times (as it can be the case when using “[ExcelFile.ColCount](~/api/FlexCel.Core/ExcelFile/ColCount.md)”).

The solutions to this problem normally can be:

1. Cache the value of VeryExpensiveFunction before entering the loop:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Count = </span><span style="color:#795E26;--shiki-dark:#DCDCAA">VeryExpensiveFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#000000;--shiki-dark:#D4D4D4"> i = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">; i &#x3C; Count; i++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">    DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>


2. If the order in which the loop executes doesn’t matter, you might simply reverse the loop:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#000000;--shiki-dark:#D4D4D4"> i = </span><span style="color:#795E26;--shiki-dark:#DCDCAA">VeryExpensiveFunction</span><span style="color:#000000;--shiki-dark:#D4D4D4">() - </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; i >= </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">; i--)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">    DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>


This way VeryExpensiveFunction will be called only once at the start, and the comparison is against “ i &gt;= 0” which is very fast.

### Avoid calling ColCount

[ExcelFile.ColCount](~/api/FlexCel.Core/ExcelFile/ColCount.md) is a very slow method in FlexCel, and it is mostly useless. To find out how many columns there are in the whole sheet, FlexCel needs to loop over all rows and find which row has the biggest column. You normally just need to know the columns in the row you are working in, not the maximum column count in the whole sheet.

> [!Note]
> 
> **Note that RowCount is very fast, the issue is with ColCount, because FlexCel stores cells in row collections.**


### Loop only over existing cells

A spreadsheet can have many empty cells in it, and normally you don’t care about them. FlexCel offers methods to retrieve only the cells with some kind of data in them (be it actual values or formats), and ignore cells that have never been modified. Use those methods whenever possible. Look at the example below to see how this can be done.

### Evil loop Example

Here we will show an innocent looking example of all the problems studied in this “Loops” section. Even when it might look harmless, it can bring the performance of your application to its knees.


<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"somefile.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">        DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>



Let’s study this by our rules. First of all, let’s see the ending conditions of the loops. As explained, xls.RowCount and xls.ColCount are called for every iteration in the loop. This is not too bad for RowCount since RowCount is fast and it is the outer loop, but it is a huge problem for Xls.ColCount, which is not only slow as mentioned earlier, but also runs in the inner loop.

So if the file has 50,000 rows and the maximum used column is column 30, you are iterating 50,000 x 30 = 1,500,000 times. xls.RowCount is called 50,000 times (since it is in the outer loop) and xls.ColCount is called 1,500,000 times. And every time ColCount is called, FlexCel needs to loop over all the 50,000 rows to find out which row has the biggest column.

 **Using this example is the surest way to kill performance**.

So, how do we improve it? The first way could be, as explained, to cache the results of RowCount and ColCount:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"somefile.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">        DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>




But while this was a huge improvement, it is not enough. By our second rule, xls.ColCount is slow, and we are calling it 50,000 times anyway. This is better than calling it 1,500,000 times, but still 50,000 times worse than what it could be. The column count is not going to change while we loop, so we can cache it outside the row loop:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"somefile.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">        DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>




So, for now we have fixed this code to rules 1) and 2). We cache the end conditions in the loop, and we avoid calling ColCount much. (A single call to ColCount isn’t a problem). But still, this code can be incredibly inefficient, and this is where rule 3) comes to play.

In this example, where our spreadsheet has 50,000 rows and 30 columns, we are looping 1,500,000 times. But do we really have 1,500,000 cells? In most cases, we don’t. Remember that **ColCount returns the maximum used column in the sheet.** So, if we have 5 columns, but we also have some helper cells in column 30 (AD), ColCount will return 30:

<img alt = "column 30" src = "../images/column-30.png" width = "589" height = "171"/>

But the loop will run as if every row had 30 columns, looping through millions of empty cells. If as in this example we only have 5 columns except for row 1, then we have 5\*50,000 + 1 cells = 250,001 cells. But we are looping 1,500,000 times. Whenever you use ColCount for the limits of the loop, you are doing a square with all the rows multiplied by all the used columns, and this will include a lot of empty cells.

We can do much better:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"somefile.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">        DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>




Note that even when ColCountInRow(r) is fast, we still cache it in the ColCountInRowVariable, as it doesn’t make sense to call it in every column loop just because. And as the used columns in every row will be different, we need to call it inside the row loop.

This last version will run millions of ways faster than the first, naïve version.

> [!Note]
> 
> If you want to read a range of cells, not the full file, you could use this code:
> 
> <pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // Loop at most until the last used row in the sheet.</span></span>
> <span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // If LastRow is for example 1.000.000, but there are only</span></span>
> <span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // 3 used rows, it makes no sense to loop over all the empty rows after row 3.</span></span>
> <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastUsedRow</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Math</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Min</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
> <span class="line"></span>
> <span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">FirstRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastUsedRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
> <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
> <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColToIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
> <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
> <span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> > </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4"> || </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#008000;--shiki-dark:#6A9955">// LastColumn does not exist.</span></span>
> <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
> <span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">--;</span></span>
> <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
> <span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#AF00DB;--shiki-dark:#C586C0">continue</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#008000;--shiki-dark:#6A9955">// This row is empty. Move to the next row.</span></span>
> <span class="line"></span>
> <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
> <span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColToIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">FirstColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
> <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
> <span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValueIndexed</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">ref</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
> <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
> <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
> <span class="line"></span></code></pre>
> 
> 
> Or, if you prefer a one-liner, just call [ExcelFile.LoopOverUsedRange](~/api/FlexCel.Core/ExcelFile/LoopOverUsedRange.md) which will do the same as what is in the code above.


## Reading Files

### Ignore formula texts if possible

By default, when you are reading a cell with “[ExcelFile.GetCellValue](~/api/FlexCel.Core/ExcelFile/GetCellValue.md)” and the cell contains a formula, FlexCel returns a [TFormula](~/api/FlexCel.Core/TFormula/index.md) class that includes the formula value and text. But returning the formula text isn’t too fast, because FlexCel needs to convert the internal representation into text for each cell.

If you don’t care about the formula texts (“=A1 + 5”), but only about the formula results (“7”), and you are reading huge files with thousands of formulas, setting:

[ExcelFile.IgnoreFormulaText](~/api/FlexCel.Core/ExcelFile/IgnoreFormulaText.md) = true

before starting to read the file can improve the performance a little.

> [!Note]
> 
> This particular tip won’t improve performance a lot, and it can make the things more complex if you ever start needing the formula texts. Make sure that the speed increase you get from it is worth it.


## Reading CSV files

When reading a CSV (comma separated values) file, FlexCel needs to parse each cell and figure out if it is a number, a date, a boolean, a formula, or maybe just a plain string. If you have millions of cells, this can be a very time-consuming process.

Here we will see some tips to make FlexCel's job easier.

### Import the full file as text.
If you don't care about converting strings, you can import everything as text. Importing everything as text is the **fastest way to read a CSV file**, and it might be a good option even if you care about some cell values, but not all of them. You can always read the full file as text and manually convert the cells you care about.

The code needed to import the full file is as follows:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    ColumnImportType</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> ColumnImportType</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#001080;--shiki-dark:#9CDCFE">FlxConsts</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">MaxColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">];</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> i</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">i</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C; </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Length</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">i</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#001080;--shiki-dark:#9CDCFE">i</span><span style="color:#000000;--shiki-dark:#D4D4D4">] = </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColumnImportType</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    ExcelFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Create a new file.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"csv.csv"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">TFileFormats</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">','</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Encoding</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UTF8</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">false</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Import the csv text.</span></span>
<span class="line"></span></code></pre>


And if you later need to convert some cell values to whatever they represent, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    TRichString</span><span style="color:#001080;--shiki-dark:#9CDCFE"> cellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#0000FF;--shiki-dark:#569CD6">as</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TRichString</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    //Remember that if you know the date formats, you can pass</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    //them as third parameter to ConvertString.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    object</span><span style="color:#001080;--shiki-dark:#9CDCFE"> value</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ConvertString</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">cellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">ref</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>


> [!Note]
> 
> If you want every cell string converted to the corresponding value, don't use this method! It will be slower than just opening the file normally. You should import everything as plain text only if you don't care about the values being all strings, or care only about some cells.


### Explicitly define which date formats your file uses.

One of the slowest parts of CSV parsing is figuring out dates. Dates (and times) can be written in many ways and combinations. So, for example, you might have "08/09/1972" in one cell, and you might have "1972-09-08" in another and maybe "08/09/1972 10:00" in a third. This is not a typical case, and you usually will use a single date format, max two, in a file.  But FlexCel still has to check, for every cell it reads, if it is a date, and what date that particular cell it is.

So if you know in advance the date and times formats used in the file, passing those to FlexCel will speed up the process significantly.
You can use code as below:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    //File formats used in the file:</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    string</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">dateFormats</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = { </span><span style="color:#A31515;--shiki-dark:#CE9178">"yyyy-MM-dd"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"yyyy-MM-dd hh:mm"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"hh:mm"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> };</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    ExcelFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Create a new file.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"csv.csv"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">TFileFormats</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">','</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">dateFormats</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Encoding</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UTF8</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">false</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Import the csv text.</span></span>
<span class="line"></span></code></pre>



 
## Reports

Reports are by design a little slower than the API, because they must read a template before, parse it and compile before filling the cells. So if you need ultimate performance, don’t use reports, use the API directly. But remember; this advice is similar to “If you need absolute performance use assembler and not C#”. Yes, you will get the most performance in assembler or the API than in C# or Reports. But it might not be worth what you lose in flexibility and ease of use.

### Avoid too many master-detail levels

In most cases, the [FlexCelReport](~/api/FlexCel.Report/FlexCelReport/index.md) overhead is virtually zero, as the code in FlexCel was designed from the start to be very efficient when running reports. But there is a case where you can see visible performance degradation and that is when you have many nested master-detail reports.

The problem here is that FlexCel works by inserting ranges of cells. If you have a template with a single range, it will insert the rows needed for every record in the database at the beginning, and then fill those rows. A single insert of n rows, this is very fast.

But if you have a master-detail report, it will first insert all the rows needed for the master, and then, for every record in the master, it will insert all the rows needed for the corresponding detail. If that detail itself has other detail then the inserts grow a lot.

Normally, for more than 3 levels of master-detail, you shouldn’t have very big reports. Most of the times this is ok, since when you have huge reports they are normally just the records of a database. Those will be used for analyzing the data because nobody is going to print or read a million row report anyway. Complex reports designed to be printed or read normally are smaller, and for small reports you don’t really need to care about performance.

### Decide whether to use LINQ or Datasets as data sources

FlexCel provides two different ways to access the data: IQueryable&lt;T&gt; objects and datasets. In theory, IQueryable objects can be a little faster because they don’t load all the data in memory, fetching it as it is needed. But in practice, there is normally not a real performance difference unless you are really memory bounded. In fact, datasets can be faster than IQueryable objects because all the data is just fetched once from the database, and once that is done you don’t hit the database anymore. And datasets are extremely efficient at fetching tables from databases.

As always, the best way to know what is faster in your cases might be testing. You might expect LINQ datatables to be a little faster with huge datasets with no master-details, and datasets to be faster in small reports with lots of nested master-detail levels.

### Load tables on demand when using Datasets

When using DataSets in the common way, you need to know in advance what tables are needed for the report, and load them before the report is run. Something like this:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#795E26;--shiki-dark:#DCDCAA">LoadTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">table1</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#795E26;--shiki-dark:#DCDCAA">LoadTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">table2</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"></span></code></pre>


This is ok if you are going to need both table1 and table2 in the report, but in more complicated cases where you don’t know in advance which tables might be used it can be a waste of resources. You might be loading table2 from the database, and only using table1 because the user checked a checkbox in the application for a “short” report that doesn’t need table2.

If you are using LINQ this isn’t a real problem; you can AddTable() as many tables as you think you might need, and the data will be fetched from the database only when that data is actually requested. But with datasets, all data is preloaded before running, so all tables will be queried from the database.

To solve this problem, FlexCel offers “on demand” loading of datasets through the **[LoadTable](~/api/FlexCel.Report/FlexCelReport//LoadTable.md)** event. Instead of using [AddTable](~/api/FlexCel.Report/FlexCelReport//AddTable.md), you can assign the “LoadTable” event in the report and only load the tables when they are actually requested by the report. For example you could call:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelReport</span><span style="color:#001080;--shiki-dark:#9CDCFE"> fr</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#795E26;--shiki-dark:#DCDCAA">NewFlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">fr</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">LoadTable</span><span style="color:#000000;--shiki-dark:#D4D4D4"> += </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> LoadTableEventHandler</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">fr_LoadTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">fr</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(...);</span></span>
<span class="line"></span></code></pre>


and define the event "fr\_LoadTable" as:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> fr_LoadTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">object</span><span style="color:#001080;--shiki-dark:#9CDCFE"> sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">LoadTableEventArgs</span><span style="color:#001080;--shiki-dark:#9CDCFE"> e</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    ((</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span><span style="color:#001080;--shiki-dark:#9CDCFE">sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">).</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">e</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TableName</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">      GetTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">e</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TableName</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#001080;--shiki-dark:#9CDCFE">TDisposeMode</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">DisposeAfterRun</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>


You could also use [DirectSQL](xref:ReportsDesignerGuide#direct-sql-in-templates) or [User Tables](xref:ReportsDesignerGuide#user-tables-defined-on-the-template) to avoid preloading the datasets.

> [!Warning]
> 
> Let us repeat: **This only applies to datasets**. When using LINQ, data is always fetched from the server when (and if) it is needed.


### Profile the SQL sent to the server when using Entity Framework

When using IQueryable&lt;T&gt; datasets as datasources for the reports, SQL is generated on the fly and sent to the database. While this is good because you are not loading the datasets fully in memory, if you don’t have the correct indexes in the database or if the queries are not correctly made, you might have a big performance impact. Sometimes the full table might be loaded from the database and then filtered locally. Make sure the SQLs sent have the correct “Where” part.

If you are using SQL Server, a simple way to check this is to run the SQL profiler in the server while running the report.

You should see two queries for every band, the first to query for the number of records in the band, and the second to retrieve the values. FlexCel needs the first query to know how many rows to insert in advance, since inserting rows in Excel is a costly operation.

The following example shows a typical log from a single table:

<img alt = "server profiler log" src = "../images/server-profiler-log.png" width = "555" height = "374"/>

You can see the “Select count” statement highlighted in the screenshot above.

Make sure that the SQL sent to the server makes sense. For some tables that have the same data repeated over and over again it might make sense to cache the results.

### Provide the Record Count if possible when using LINQ Datasets

FlexCel does its reports by inserting rows and columns. As inserting a row or column isn’t a cheap operation, it tries to minimize the number of inserts. So, if you have a table with 1000 rows, FlexCel won’t do 1000 inserts of one row each; it will ask for the row count to the database, and insert 1000 rows in a single pass.

For datasets this isn’t an issue, as the dataset has all data in memory: the row count is a very fast operation just returning the length of the internal array that holds the data in memory. But when using LINQ datasets, this is not always the case. It is ok for List&lt;…&gt; collections since again “Count” will be called and that is fast. But in Entity Framework an SQL “Select count \* from…” will be sent to the server, and in the worst case LINQ might need to iterate through all values in the IEnumerable to get the count.

If the collection that holds your objects is slow to compute the count, and you know the count anyway, you can tell FlexCel the record count by having a field “\_\_FlexCelCount” in your business object. For example:

Class MyBusinessObject
{
...
    public int \_\_FlexCelCount{get;}
}

If FlexCel finds a column named “\_\_FlexCelCount” in your collection, it will assume this is the value of the row count, and it won’t call “Count()” in the collection.

Please note that this is a last resort optimization. Count should be fast anyway for most cases, and by adding a “\_\_FlexCelCount” field to your business objects, you will probably just making them more complex without any real gain. We provide this for really special situations, but this optimization isn’t something that should normally be done.

### Avoid Microsoft Distributed Transaction Coordinator (MSDTC) when using Entity Framework

When using Entity Framework as data sources, you normally need to run the report inside a “**Snapshot**” transaction to avoid data being modified while the report is running. If you don’t open the database connection before running the report, transactions might be promoted to distributed transactions, as the connection will be opened and closed many times while running the report. When the connection is opened a second time inside the transaction, it will be promoted to distributed.

See

http://www.digitallycreated.net/Blog/48/entity-framework-transactionscope-and-msdtc

for more information.

### Prefer snapshot transactions to serializable transactions

When reading the data for a report, there are two transaction levels that can be used to avoid inconsistent data: **snapshot** or **serializable**. While both will provide consistent data, “serializable” provides it by locking the rows that are being used, therefore blocking other applications to modify the data while the report is running. “Snapshot” transactions on the other side operate in a copy of the data, allowing the other applications to continue working in the data while the report is running.

If your database supports snapshot transactions, and your reports take a while to run, and other users might want to modify the data while the report is running, snapshot transactions are a better choice.
