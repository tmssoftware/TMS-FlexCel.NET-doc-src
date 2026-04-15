---
uid: GettingStarted
---

# Getting Started with FlexCel Studio for the .NET Framework


## 0. Before starting: Choosing how to install and reference FlexCel

When installing FlexCel, there are 2 options:
1. Download the exe setup. This is the preferred way to **install** FlexCel in Windows, since it will install the NuGet package, the libraries, the examples and docs.

2. Download the NuGet packages. This includes only the NuGet packages (which are also included in the exe setup), but doesn't include example code or docs, and won't register the NuGet source in your machine. This is the preferred way to install FlexCel in platforms different from Windows, and you can find more information on how to install it on the [installation guide](xref:InstallationGuide#registering-the-flexcel-nuget-packages).

Once you have FlexCel installed, you need to decide how to **reference** it. There are 2 ways you can reference FlexCel:
1. Install via NuGet packages. This is a standard installation same as any other NuGet installation, but with the difference that FlexCel is not stored in [nuget.org](https://www.nuget.org)
   How to install via NuGet is detailed step by step in the [installation guide](xref:InstallationGuide#referencing-the-flexcel-nuget-packages)

2. Install by manually referencing the assemblies. This is possible in all platforms except in .NET Core, where the only option is via NuGet.

How you decide to reference the assemblies is up to you: .NET is moving from a monolithic framework to a framework "on demand" via NuGet, and so we would recommend you to use NuGet too. But if you prefer to reference the assemblies directly, you can do that too.

> [!Tip]
> 
> If you are unsure, just install the exe setup and use the FlexCel NuGet packages.



## 1. Creating an Excel file with code

The simplest way to use FlexCel is to use the [XlsFile](~/api/FlexCel.XlsAdapter/XlsFile/index.md) class to manipulate files.


To get started, create an empty Console application and save it.
[Add the TMS.FlexCel NuGet package to your application](xref:InstallationGuide#referencing-the-flexcel-nuget-packages) or [add a manual reference to FlexCel.dll](xref:InstallationGuide#manually-referencing-flexcel)

Then replace all the text in the file by the following:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Core</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">namespace</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Samples</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MainClass</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Main</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">args</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Create a new empty Excel file, with default formatting as if it was created by Excel 2019.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Different Excel versions can have different formatting when they create</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //an empty file, so for example</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Excel 2003 will have a default font of Arial, and 2019 will use Calibri.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //This format is anyway the starting format, you can change it all later.</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">            XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">TExcelFileFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">v2019</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Enters a string into A1.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"Hello from FlexCel!"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Enters a number into A2.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Note that xls.SetCellValue(2, 1, "7") would enter a string.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">7</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Enter another floating point number.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //All numbers in Excel are floating point,</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //so even if you enter an integer, it will be stored as double.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">3</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">11.3</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Enters a formula into A4.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">4</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TFormula</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"=Sum(A2:A3)"</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            //Saves the file to the "Documents" folder.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Save</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">IO</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFolderPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SpecialFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Personal</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">"test.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>


And that is it. You have just made an application that creates an Excel file. Of course we are just scratching the surface:
we will see more advanced uses later in this guide.

> [!Note]
> 
> This sample deduces the file format from the file name. If you saved as "test.**xls**", the file format would be **xls**, not xlsx.
> You can specify the file format in a parameter to the "Save" method if needed; for example when saving to streams.


## 2. Creating a more complex file with code
While creating a simple file is simple (as it should), the functionality in Excel is quite big, and it can be hard to find out the exact method to do something.
FlexCel comes with a tool that makes this simpler:

#### 2.1 Open APIMate
When you install FlexCel, it will install a tool named **APIMate**. You can access it by going to the Start Menu and searching for APIMate.

You can also download APIMate for your operating system from the following locations:

  * [APIMate for Windows](https://download.tmssoftware.com/flexcel/tools/net/ApiMate.zip)
  * [APIMate for macOS arm64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate.dmg)
  * [APIMate for Linux x64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate-linux-x64.tar.gz)
  * [APIMate for Linux arm64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate-linux-arm64.tar.gz)
  * [APIMate for Windows arm64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate-win-arm64.zip)



Or you can compile it from source (sources are included when you install FlexCel).

#### 2.2. Create a file in Excel with the functionality you want.
To get the best results, keep the file simple. Say you want to find out how to add an autofilter, create an empty file in FlexCel and add an autofilter. If you want to find out how to format a cell with a gradient, create a different file and format one cell with a gradient.

Using simple files will make it much easier to find the relevant code in APIMate

#### 2.3. Open the file with APIMate
APIMate will tell you the code you need to recreate the file you created in Excel with FlexCel. You can see the code as C# or VB.NET.

You can keep the xls/x file open in both Excel and APIMate, modify the file in Excel, save, press "Refresh" in APIMate to see the changes.

Imagine you have this file, with a cell formatted in blue:

<img alt = "excel for apimate" src = "../images/excel-for-apimate.png" width = "378" height = "294"/>

When you open it in apimate, you should see this code which is the code you need to write in FlexCel to generate the same file:

<img alt = "apimate example" src = "../images/apimate-example.png" width = "721" height = "495"/>

Note that there is a language button in the toolbar where you can choose which language you want the code to be.

## 3. Reading a file
There is a complete example on Reading files in the documentation. But for simple reading, you can do as follows:


Create a new Console application, and write the following code:


<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Core</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">namespace</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FileReader</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MainClass</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Main</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">args</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">            XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">IO</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFolderPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SpecialFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Personal</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">"test.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ActiveSheetByName</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Sheet1"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;  </span><span style="color:#008000;--shiki-dark:#6A9955">//we'll read sheet1. We could loop over the existing sheets by using xls.SheetCount and xls.ActiveSheet </span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++) </span><span style="color:#008000;--shiki-dark:#6A9955">//Don't use xls.ColCount as it is slow: https://doc.tmssoftware.com/flexcel/net/guides/performance-guide.html#avoid-calling-colcount</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">                    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">                    object</span><span style="color:#001080;--shiki-dark:#9CDCFE"> cell</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValueIndexed</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">ref</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">                    TCellAddress</span><span style="color:#001080;--shiki-dark:#9CDCFE"> addr</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TCellAddress</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                    Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Write</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Cell "</span><span style="color:#000000;--shiki-dark:#D4D4D4"> + </span><span style="color:#001080;--shiki-dark:#9CDCFE">addr</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">CellRef</span><span style="color:#000000;--shiki-dark:#D4D4D4"> + </span><span style="color:#A31515;--shiki-dark:#CE9178">" "</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">cell</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"is empty."</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    else</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">cell</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TRichString</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"has a rich string."</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    else</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">cell</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"has a string."</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    else</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">cell</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Double</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"has a number."</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    else</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">cell</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#0000FF;--shiki-dark:#569CD6"> bool</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"has a bool."</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    else</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">cell</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TFlxFormulaErrorValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"has an error."</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    else</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">cell</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TFormula</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"has a formula."</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    else</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Console</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteLine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Error: Unknown cell type"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>



## 4. Manipulating files

APIMate will tell you about a huge number of things, like how to paint a cell in red, or how to insert an autofilter.
But there are some methods that APIMate can't tell you about, and from those the most important are the manipulating methods:

* Use [ExcelFile.InsertAndCopyRange](~/api/FlexCel.Core/ExcelFile/InsertAndCopyRange.md) for inserting rows or column or ranges of cells. Also for copying ranges or cells or full rows or full columns.
Or for inserting and copying cells/columns/rows in one operation (like pressing "Copy/Insert copied cells" in Excel).
It can also copy the cells from one sheet to the same sheet, to another sheet, or to another sheet in another file.
InsertAndCopyRange is a heavily overloaded method, and it can do many things depending on the parameters you pass to it.

* Use [ExcelFile.DeleteRange](~/api/FlexCel.Core/ExcelFile/DeleteRange.md) to delete ranges of cells, full rows or full columns.

* Use [ExcelFile.MoveRange](~/api/FlexCel.Core/ExcelFile/MoveRange.md) to move a range, full rows or full columns from one place to another.

* Use [ExcelFile.InsertAndCopySheets](~/api/FlexCel.Core/ExcelFile/InsertAndCopySheets.md) to insert a sheet, to copy a sheet, or to insert and copy a sheet in the same operation.

* Use [ExcelFile.DeleteSheet](~/api/FlexCel.Core/ExcelFile/DeleteSheet.md) to delete a sheet.

## 5. Creating Reports

You can create Excel files with code as shown above, but FlexCel also includes a reporting engine which uses Excel as the report designer.
When using reports you create a template in Excel, write some tags on it, and run the report.
FlexCel will replace those tags by the values from a database or memory.

1. Create an empty file in Excel

2. In cell A1 of the first sheet, write <#Customer.Name>. In cell B1 write <#Customer.Address>

3. In the ribbon, go to "Formulas" tab, and press "Name manager" (In Excel for macOS or Excel 2003, go to Menu->Insert->Name->Define)

4. Create a name "__Customer__" that refers to "=Sheet1!$A$1".
The name is case insensitive, you can write it in any mix of upper and lower case letters.
It needs to start with two underscores ("\_") and end with two underscores too. We could use a single underscore for bands that don't take the full row or "I\_" or "I\_\_" for column reports instead, but this is for more advanced uses.

5. Save the file as "report.template.xlsx" in the "Documents" folder

6. Create a new Console app, save it as "CustomerReport", and paste the following code:


<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Collections</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Generic</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Core</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Report</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">namespace</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Samples</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> MainClass</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Main</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] </span><span style="color:#001080;--shiki-dark:#9CDCFE">args</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> List</span><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4">>();</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Bill"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"555 demo line"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> });</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Joe"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"556 demo line"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> });</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelReport</span><span style="color:#001080;--shiki-dark:#9CDCFE"> fr</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                fr</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Customer"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                fr</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                    System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">IO</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFolderPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SpecialFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Personal</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">"report.template.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">),</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                    System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">IO</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFolderPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SpecialFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Personal</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">"result.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                );</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Customer</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>



> [!Note]
> 
> If creating a macOS Console application, you will need to add a reference to System.Data, System.Xml and XamMac or MonoMac
> to the app. You might also need to copy XamMac.dll or MonoMac.dll to your output folder. And in a console application, you will
> need to initialize the Cocoa framework by calling MonoMac.AppKit.NSApplication.Init()
> For normal macOS applications you will not need to do anything: This applies only to Console macOS apps.



## 6. Exporting a file to pdf

FlexCel offers a lot of options to export to pdf, like PDF/A, exporting font subsets, signing the generated pdf documents, etc. This is all shown in the examples and documentation. But for a simple conversion between xls/x and pdf you can use the following code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> ExportToPdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> inFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> outFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">inFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Render</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelPdfExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Export</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">outFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## 7. Exporting a file to html

As usual, there are too many options when exporting to html to show here: Exporting as HTML 3.2, HTML 4 or HTML 5, embedding images or css, exporting each sheet as a tab and a big long list of etc. And as usual, you can find all the options in the documentation and examples.

For this getting started guide, we will show how to do an export with the default options of the active sheet.

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> ExportToHtml</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> inFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> outFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">inFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> html</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Render</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelHtmlExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            html</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Export</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">outFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>


## 8. Browsing through the Examples

FlexCel comes with more than 50 examples of how to do specific things. You can open each demo as a standalone project, but you can also use the included "Demo Browser" (this is MainDemo.csproj) to look at them all in a single place.

You can search for specific keywords at the top right of the main screen, to locate the demos that deal with specific features. So for example if you are looking for demos which show encryption, you will write "encrypt" in the search box:

<img alt = "main demo" src = "../images/main-demo.png" width = "709" height = "356"/>

## 9. This ends this small guide, but there is much more.
 Make sure to take a look at all the other documents available here. You can use the tabs at the top of this site to read the different sections.
