---
uid: ASP.NET_HTML_Viewer-VB.Net_/_Desktop_/_25.Printing_and_Exporting
description: ASP.NET_HTML_Viewer-VB.Net_/_Desktop_/_25.Printing_and_Exporting
---


# Using the FlexCel ASP viewer component (VB.Net / Desktop / 25.Printing and Exporting)

> [!Note]
> This demo is available in your FlexCel installation at ***&lt;FlexCel Install Folder>*\\samples\\vb\\VS2026\\Desktop\\25\.Printing and Exporting\\50\.ASP\.NET HTML Viewer** and also at [https:&#8203;//&#8203;github.&#8203;com/&#8203;tmssoftware/&#8203;TMS-&#8203;FlexCel.&#8203;NET-&#8203;demos/&#8203;tree/&#8203;master/&#8203;vb/&#8203;VS2026/&#8203;Desktop/&#8203;Modules/&#8203;25.&#8203;Printing and Exporting/50.ASP.NET HTML Viewer](https://github\.com/tmssoftware/TMS\-FlexCel\.NET\-demos/tree/master/vb/VS2026/Desktop/Modules/25\.Printing%20and%20Exporting/50\.ASP\.NET%20HTML%20Viewer)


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

### Default.aspx.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Data</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Configuration</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.Security</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI.WebControls</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI.WebControls.WebParts</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI.HtmlControls</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Core</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.XlsAdapter</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Render</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.AspNet</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">_Default</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Inherits System.Web.UI.Page</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Protected</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Page_Load</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls </span><span style="color:#000000;--shiki-dark:#D4D4D4">As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> DefaultFile </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Server</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">MapPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"~/default.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">		If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> IsPostBack </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Uploader.HasFile </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				xls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Uploader.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileContent</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			Else</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				xls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DefaultFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			End If</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">		Else</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			xls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DefaultFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">		End If</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Viewer.HtmlExport.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ImageNaming</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = TImageNaming.Guid</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Viewer.HtmlExport.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Viewer.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RelativeImagePath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"images"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Viewer.HtmlExport.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FixIE6TransparentPngSupport</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> True</span><span style="color:#008000;--shiki-dark:#6A9955"> 'This is only needed if you are using IE and there are transparent png files.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Viewer.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ImageExportMode</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = TImageExportMode.TemporaryFiles</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Sub</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">End Class</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


