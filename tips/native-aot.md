---
uid: NativeAOT
---


# Using native AOT

Starting with FlexCel 7.23, we support [.NET Native AOT](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/), when using .NET 9.0. Native AOT (Ahead-of-Time) compilation allows you to compile your .NET applications into fully self-contained native executables, improving startup time and reducing runtime dependencies. However, there are some important considerations when using FlexCel with Native AOT.


## Supported Features in FlexCel under .NET Native AOT
 
  1\.  Excel File Manipulation:

      -   Creating, reading, and modifying Excel files is fully supported.
      -   Classes like XlsFile, and methods such as SetCellValue, GetCellValue, and Save work seamlessly under Native AOT.
  

  2\.  PDF, HTML, SVG and Image Rendering:
  
      -   Rendering Excel files to PDF or images is fully supported.
      -   Classes like FlexCelPdfExport and FlexCelImgExport function as expected.
  

  3\.  Core FlexCel Features:
  
      -   All non-report-related functionality, including working with formulas, charts, and cell formatting, is supported.

## Partially Supported Features: Reporting

The FlexCel reporting engine is not fully supported under .NET Native AOT. Reports rely on runtime reflection, which may not work properly in Native AOT because of its aggressive trimming and because runtime-code generation is unavailable.

### Issues with Reports

The reporting engine works with two kinds of data sources. [DataSets](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/ado-net-datasets)  and [IQueryable objects](https://learn.microsoft.com/en-us/dotnet/api/system.linq.iqueryable?view=net-9.0) like for example a List<T>.

  - DataSets do not completely support AOT. Simple stuff will work, but for example, filtering by a column might not. This is also constantly changing: What doesn't work today might work tomorrow with newer .NET releases. So we can't provide a list of what works and what doesn't, but simple stuff should surely work.

  - LINQ is also not fully supported in AOT, and we also use Reflection to get the names of the fields. Still, most simple reports using LINQ will work, but there is an **important** thing to take into account:

> [!Important]
> 
>   When using AOT, the linker aggressively removes classes and methods that aren't used. As [FlexCelReport](~/api/FlexCel.Report/FlexCelReport/index.md) reads the properties via reflection, the classes you pass to [FlexCelReport.AddTable](~/api/FlexCel.Report/FlexCelReport/AddTable.md) must be annotated with the [DynamicallyAccessedMembers](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.dynamicallyaccessedmembersattribute) attribute. For example:
> 
>   <pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4"> [</span><span style="color:#267F99;--shiki-dark:#4EC9B0">DynamicallyAccessedMembers</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DynamicallyAccessedMemberTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">PublicMethods</span></span>
>   <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                           | </span><span style="color:#001080;--shiki-dark:#9CDCFE">DynamicallyAccessedMemberTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">PublicProperties</span><span style="color:#000000;--shiki-dark:#D4D4D4">)]</span></span>
>   <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">  class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Customer</span></span>
>   <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">  {</span></span>
>   <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">      public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> FirstName</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
>   <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">      public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastName</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
>   <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">  }  </span></span>
>   <span class="line"></span>
>   <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">  ...</span></span>
>   <span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">  Report</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">CustomerList</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//Customer is annotated to preserve both private and public properties.</span></span>
>   <span class="line"></span></code></pre>
>   
>   


  - Besides the issues with the two data sources we support, there are also a couple of things like sorting or filtering in the template, that won't work with AOT. Due to the dynamic nature of the reports, we can't know if a certain template is compatible or not with AOT before running the report, but if you keep them simple and annotate the classes you pass to AddTable, they should work.

> [!Note]
> 
>   FlexCelReport uses warnings to let you know its limitations. Look at [the example](#example) on this page for more information.
>   



## Best Practices for Using FlexCel with .NET Native AOT
  1\.  Use .NET 9 or Later:
    -   While Native AOT is also available in .NET 8, we use some features only available in .NET 9 and above.

  
  2\.  Check Reports:
    -   If your application requires report generation, consider running it on a standard .NET runtime instead of Native AOT.
    -   Alternatively, generate the reports in a separate process that doesn't use Native AOT.
    -   If using reports directly, ensure that all the classes you use are annotated with the [DynamicallyAccessedMembers](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis.dynamicallyaccessedmembersattribute) attribute.

  
  3\.  Test Your Application:
    -   Native AOT introduces unique runtime behaviors. Test your application thoroughly, especially if it involves reflection or dynamic operations.

## Example

In this section, we will construct a Native AOT app using reports from scratch, and analyze what is happening.

1\. Create a new .NET console app, and name it native-aot.

2\. In the nuget package manager, add FlexCel.

3\. Type the following code into Program.cs:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Report</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> List</span><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4">></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    new</span><span style="color:#000000;--shiki-dark:#D4D4D4">() { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"1 Microsoft Way, Redmond, WA 98052, US"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> },</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    new</span><span style="color:#000000;--shiki-dark:#D4D4D4">() { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Apple"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Apple One Apple Park Way Cupertino, CA 95014"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> },</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    new</span><span style="color:#000000;--shiki-dark:#D4D4D4">() { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Google"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"1600 Amphitheatre Parkway in Mountain View, California"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">};</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> report</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">report</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"customers"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">report</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">AppContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BaseDirectory</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">@"..\..\..\..\..\template.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">),</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">           Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">AppContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BaseDirectory</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">@"..\..\..\..\..\result.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Customer</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> required</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> UpperName</span><span style="color:#000000;--shiki-dark:#D4D4D4"> => </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToUpper</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> required</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


4\. Create a file in Excel:
  - In Cell A1, type `<#customers.uppername>`
  - In Cell B1, type `<customers.address>`
  - In Ribbon->Formulas->Name manager, create a new name. Name it `__Customers__` and select =Sheet1!$A$1 in the "Refers to" field.
  - Save the file as "template.xlsx" in the same folder where Program.cs is.

5\. Make sure `PublishAOT` is true in your project options:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">Project</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> Sdk</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"Microsoft.NET.Sdk"</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">PropertyGroup</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">    &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">OutputType</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">Exe</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">OutputType</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">    &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">TargetFramework</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">net9.0</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">TargetFramework</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">    &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">PublishAot</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">true</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">PublishAot</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">PropertyGroup</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">Project</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"></span></code></pre>


6\. At the time of this writing, you can't run the app from Visual Studio. So open a console window, `cd <folder where Programs.cs is>` and type

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA"> dotnet</span><span style="color:#A31515;--shiki-dark:#CE9178"> publish</span><span style="color:#0000FF;--shiki-dark:#569CD6"> -r</span><span style="color:#A31515;--shiki-dark:#CE9178"> win-x64</span><span style="color:#0000FF;--shiki-dark:#569CD6"> -c</span><span style="color:#A31515;--shiki-dark:#CE9178"> Release</span><span style="color:#A31515;--shiki-dark:#CE9178"> .</span><span style="color:#EE0000;--shiki-dark:#D7BA7D">\n</span><span style="color:#A31515;--shiki-dark:#CE9178">ative-aot.csproj</span></span>
<span class="line"></span></code></pre>


Among others, you should see the following warnings:
<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span>warning IL2026: Using member 'FlexCel.Report.FlexCelReport.FlexCelReport(Boolean)' which has 'RequiresUnreferencedCodeAttribute' can break functionality when trimming application code. FlexCelReport is not fully compatible with Native AOT. See https://doc.tmssoftware.com/flexcel/net/tips/native-aot.html</span></span>
<span class="line"><span></span></span></code></pre>

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span>warning IL3050: Using member 'FlexCel.Report.FlexCelReport.FlexCelReport(Boolean)' which has 'RequiresDynamicCodeAttribute' can break functionality when AOT compiling. FlexCelReport is not fully compatible with Native AOT. See https://doc.tmssoftware.com/flexcel/net/tips/native-aot.html.</span></span>
<span class="line"><span></span></span></code></pre>


This is us telling you that the reports might not work as expected. FlexCelReports is in itself a "compiler" that compiles and run a template written in Excel, so we can't give you more detailed warnings than this. We don't know which features your template will use. And the only way to find out, is to run the report and see if it works.

> [!Note]
> 
> If a report doesn't work, it will just crash. So there is no need to test for bugs in the generated files: If the report runs, the results are correct.



> [!Important]
> 
> To see all the warnings, you need to compile from the command line, using `dotnet publish`. While Visual Studio
>  will show you some warnings, you can never be sure you are seeing them all.


So let's try it! If everything went according to the plan, the app should run without issues.

Done? Not really. There is some more stuff worth investigating.
If you remember, we told you above to annotate your classes with DynamicallyAccessedMembers. But in this example we didn't, and the report run correctly. How did this happen?

We specifically used a property, "UpperName" which isn't used anywhere, and so it should have been trimmed:

<img alt = "upper name not used" src = "../images/upper-name-not-used.png" width = "471" height = "206"/>

Still, it worked. What happens is that we called [FlexCelReport.AddTable](~/api/FlexCel.Report/FlexCelReport/AddTable.md), the method itself is annotated with DynamicallyAccessedMembers, and so the trimmer knows that it shouldn't remove the property. If we removed that attribute from AddTable, we would get the following error:


    Unhandled exception. FlexCel.Core.FlexCelCoreException: Error in cell Sheet1!A1: "Column "uppername" does not exist on table "customers""
    ---> FlexCel.Core.FlexCelCoreException: Column "uppername" does not exist on table "customers"
       at FlexCel.Core.FlxMessages.ThrowException(FlxErr, Object[]) + 0x3b
       at FlexCel.Report.TSectionDataSet.Create(ExcelFile, TStackData, Int32, TOneCellValue, TRichString, TBand, Int32, FlexCelReport, Boolean) + 0x6c3



But we can't always trust the code analyzer to figure it out by itself. In a more complex setting, for example if your code is in an assembly that is called by another one, the code analyzer might fail to discover that the property shouldn't be trimmed. So to be safe **make sure to always annotate the classes you pass to FlexCelReport with DynamicallyAccessedMembers**

The code below is how we should have written the app:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Report</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Diagnostics</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">CodeAnalysis</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> List</span><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4">></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    new</span><span style="color:#000000;--shiki-dark:#D4D4D4">() { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"1 Microsoft Way, Redmond, WA 98052, US"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> },</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    new</span><span style="color:#000000;--shiki-dark:#D4D4D4">() { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Apple"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Apple One Apple Park Way Cupertino, CA 95014"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> },</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    new</span><span style="color:#000000;--shiki-dark:#D4D4D4">() { </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Google"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"1600 Amphitheatre Parkway in Mountain View, California"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">};</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> report</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">report</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"customers"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">report</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">AppContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BaseDirectory</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">@"..\..\..\..\..\template.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">),</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">           Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">AppContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BaseDirectory</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">@"..\..\..\..\..\result.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#267F99;--shiki-dark:#4EC9B0">DynamicallyAccessedMembers</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DynamicallyAccessedMemberTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">PublicMethods</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                             | </span><span style="color:#001080;--shiki-dark:#9CDCFE">DynamicallyAccessedMemberTypes</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">PublicProperties</span><span style="color:#000000;--shiki-dark:#D4D4D4">)]</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Customer</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> required</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> UpperName</span><span style="color:#000000;--shiki-dark:#D4D4D4"> => </span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToUpper</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> required</span><span style="color:#0000FF;--shiki-dark:#569CD6"> string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Address</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>



