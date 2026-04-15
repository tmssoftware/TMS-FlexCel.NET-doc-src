---
uid: ASP.NET_HTML_Viewer-CSharp_/_Desktop_/_25.Printing_and_Exporting
description: ASP.NET_HTML_Viewer-CSharp_/_Desktop_/_25.Printing_and_Exporting
---


# Using the FlexCel ASP viewer component (C# / Desktop / 25.Printing and Exporting)

> [!Note]
> This demo is available in your FlexCel installation at ***&lt;FlexCel Install Folder>*\\samples\\csharp\\VS2026\\Desktop\\25\.Printing and Exporting\\50\.ASP\.NET HTML Viewer** and also at [https:&#8203;//&#8203;github.&#8203;com/&#8203;tmssoftware/&#8203;TMS-&#8203;FlexCel.&#8203;NET-&#8203;demos/&#8203;tree/&#8203;master/&#8203;csharp/&#8203;VS2026/&#8203;Desktop/&#8203;Modules/&#8203;25.&#8203;Printing and Exporting/50.ASP.NET HTML Viewer](https://github\.com/tmssoftware/TMS\-FlexCel\.NET\-demos/tree/master/csharp/VS2026/Desktop/Modules/25\.Printing%20and%20Exporting/50\.ASP\.NET%20HTML%20Viewer)


## Overview


A simple example on how to use the component FlexCelAspViewer to display
xls files as html in a web browser.

> [!Note]
> 
> This demo **does not run from MainDemo** 


In order to run this demo, open the website by doing: Menu-\>File-\>Open-\>Website

and pointing to the Modules\\25.Printing and Exporting\\50.ASP.NET HTML
Viewer folder.

## Concepts

- In this demo we will use TemporaryFiles to create
  the images. This will create all images as GUIDs in the \"images\"
  folder. Images older than 15 minutes will be deleted when a new
  page is requested, and there is an \"overflow guard\" that
  prevents having more than 5000 images in the images folder.

- If you wanted to use HttpHandlers to return the images, you would
  need to add the following lines to **web.config:**

  <pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">httpHandlers</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
  <span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">add</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> verb</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"*"</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> path</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"flexcelviewer.ashx"</span></span>
  <span class="line"><span style="color:#E50000;--shiki-dark:#9CDCFE">    type</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"FlexCel.AspNet.UniqueTemporaryFilesImageHandler,FlexCel.AspNet"</span><span style="color:#800000;--shiki-dark:#808080">/></span></span>
  <span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">httpHandlers</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
  <span class="line"></span></code></pre>
  

  This has already been done in the example, so you just need to switch
  the image mode to use UniqueTemporaryFiles.

- In order to delete the temporary images once the timeout has
  happened, we use ImageTimeout and MaxTemporaryImages. Make
  sure you have rights to delete images in the image folders for
  this to work. You could also manually delete the images with a
  script on the server.

- FlexCelAspViewer is great for small sites, but due to the way it
  handles images, it might not scale enough if you do not provide
  a custom image handler. (make sure you read the [FlexCel HTML Exporting guide](~/guides/html-exporting-guide.md)).

## Files

### Default.aspx.cs

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Data</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Configuration</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Web</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Web</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Security</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Web</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UI</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Web</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UI</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">WebControls</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Web</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UI</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">WebControls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">WebParts</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Web</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UI</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">HtmlControls</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Core</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Render</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">AspNet</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> partial</span><span style="color:#0000FF;--shiki-dark:#569CD6"> class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> _Default</span><span style="color:#000000;--shiki-dark:#D4D4D4"> : </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Web</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UI</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Page</span><span style="color:#000000;--shiki-dark:#D4D4D4"> </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    protected</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Page_Load</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">object</span><span style="color:#001080;--shiki-dark:#9CDCFE"> sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">EventArgs</span><span style="color:#001080;--shiki-dark:#9CDCFE"> e</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> DefaultFile</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Server</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">MapPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"~/default.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">IsPostBack</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">Uploader</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">HasFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Uploader</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileContent</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            else</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DefaultFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        else</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DefaultFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">HtmlExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ImageNaming</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TImageNaming</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Guid</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">HtmlExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RelativeImagePath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"images"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">HtmlExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FixIE6TransparentPngSupport</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">;  </span><span style="color:#008000;--shiki-dark:#6A9955">//This is only needed if you are using IE and there are transparent png files.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ImageExportMode</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TImageExportMode</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TemporaryFiles</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


