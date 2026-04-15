---
uid: Reporting_Tutorial-VB.Net_/_Desktop_/_20.Reports
description: Reporting_Tutorial-VB.Net_/_Desktop_/_20.Reports
---


# Step by step tutorial on FlexCel reports (VB.Net / Desktop / 20.Reports)

> [!Note]
> This demo is available in your FlexCel installation at ***&lt;FlexCel Install Folder>*\\samples\\vb\\VS2026\\Desktop\\20\.Reports\\A0\.Reporting Tutorial** and also at [https:&#8203;//&#8203;github.&#8203;com/&#8203;tmssoftware/&#8203;TMS-&#8203;FlexCel.&#8203;NET-&#8203;demos/&#8203;tree/&#8203;master/&#8203;vb/&#8203;VS2026/&#8203;Desktop/&#8203;Modules/&#8203;20.&#8203;Reports/&#8203;A0.&#8203;Reporting Tutorial](https://github\.com/tmssoftware/TMS\-FlexCel\.NET\-demos/tree/master/vb/VS2026/Desktop/Modules/20\.Reports/A0\.Reporting%20Tutorial)


## Overview


This demo is the completed project from the FlexCel reporting tutorial
video at

https://www.tmssoftware.com/flexcel/tutorial.htm

**Note**: This demo **does not run from MainDemo** and it needs **.NET
2.0 or newer.**

It also needs the **Adventure Works demo database** from

http://www.codeplex.com/MSFTDBProdSamples/Release/ProjectReleases.aspx?ReleaseId=4004
(SQLServer 2005)

or

http://www.codeplex.com/MSFTDBProdSamples/Release/ProjectReleases.aspx?ReleaseId=8392
(SQLServer 2008)

In order to run this demo, open the website from Visual Studio 2005 or
newer, by doing: Menu-\>File-\>Open-\>Website

and pointing to the \"Modules\\20.Reports\\A0.Reporting Tutorial\"
folder.

## Concepts

- Concepts are explained in the video. This is just the finished code
  and template so you can take a look at it.

- In order to actually run this demo, you might need to edit
  **web.config** and change the connection settings for your SQL
  Server.

## Files

### Default.aspx.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Collections</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Configuration</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Data</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.Security</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI.HtmlControls</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI.WebControls</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Web.UI.WebControls.WebParts</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Core</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.XlsAdapter</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Render</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Report</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.IO</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">_Default</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Inherits System.Web.UI.Page</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Protected</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Page_Load</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	Private Function </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ExcelFile</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Result </span><span style="color:#000000;--shiki-dark:#D4D4D4">As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">True</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Result.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#795E26;--shiki-dark:#DCDCAA">MapPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"~/App_Data/template.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Using fr As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			LoadData</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">fr</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			fr.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"ReportCaption"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"Hello from FlexCel!"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			fr.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Result</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			Return</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Result</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">		End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Function</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	Private Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">LoadData</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> fr As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Data </span><span style="color:#000000;--shiki-dark:#D4D4D4">As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">DataSet1</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ProductAdapter </span><span style="color:#000000;--shiki-dark:#D4D4D4">As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">DataSet1TableAdapters.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ProductTableAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		ProductAdapter.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Fill</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Data.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Product</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ProductPhotoAdapter </span><span style="color:#000000;--shiki-dark:#D4D4D4">As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">DataSet1TableAdapters.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ProductPhotoTableAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		ProductPhotoAdapter.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Fill</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Data.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ProductPhoto</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ProductProductPhotoAdapter </span><span style="color:#000000;--shiki-dark:#D4D4D4">As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">DataSet1TableAdapters.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ProductProductPhotoTableAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		ProductProductPhotoAdapter.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Fill</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Data.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ProductProductPhoto</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		fr.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Data</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Protected</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Button1_Click</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ExcelFile</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		FlexCelAspViewer1.HtmlExport.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Sub</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Protected</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Button2_Click</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ExcelFile</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Using ms As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">MemoryStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			xls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Save</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			ms.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Position</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Clear</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddHeader</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Content-Disposition"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"attachment; filename=Test.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddHeader</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Content-Length"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, ms.Length.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToString</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.ContentType = </span><span style="color:#A31515;--shiki-dark:#CE9178">"application/excel"</span><span style="color:#008000;--shiki-dark:#6A9955"> 'octet-stream";</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">BinaryWrite</span><span style="color:#000000;--shiki-dark:#D4D4D4">(ms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToArray</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">		End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Sub</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Protected</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Button3_Click</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ExcelFile</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Using ms As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">MemoryStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Using pdf As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">FlexCelPdfExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				pdf.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				pdf.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">BeginExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ms</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				pdf.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ExportAllVisibleSheets</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">False</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"FlexCel"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				pdf.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">EndExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				ms.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Position</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">				Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Clear</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">				Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddHeader</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Content-Disposition"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"attachment; filename=Test.pdf"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">				Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddHeader</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Content-Length"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, ms.Length.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToString</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">				Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.ContentType = </span><span style="color:#A31515;--shiki-dark:#CE9178">"application/pdf"</span><span style="color:#008000;--shiki-dark:#6A9955"> 'octet-stream";</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">				Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">BinaryWrite</span><span style="color:#000000;--shiki-dark:#D4D4D4">(ms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToArray</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">				Response</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">		End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Sub</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">End Class</span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"></span></code></pre>


