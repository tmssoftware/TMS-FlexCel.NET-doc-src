---
uid: Images-VB.Net_/_Desktop_/_20.Reports
description: Images-VB.Net_/_Desktop_/_20.Reports
---


# Images (VB.Net / Desktop / 20.Reports)

> [!Note]
> This demo is available in your FlexCel installation at ***&lt;FlexCel Install Folder>*\\samples\\vb\\VS2026\\Desktop\\20\.Reports\\65\.Images** and also at [https:&#8203;//&#8203;github.&#8203;com/&#8203;tmssoftware/&#8203;TMS-&#8203;FlexCel.&#8203;NET-&#8203;demos/&#8203;tree/&#8203;master/&#8203;vb/&#8203;VS2026/&#8203;Desktop/&#8203;Modules/&#8203;20.&#8203;Reports/&#8203;65.&#8203;Images](https://github\.com/tmssoftware/TMS\-FlexCel\.NET\-demos/tree/master/vb/VS2026/Desktop/Modules/20\.Reports/65\.Images)


## Overview


Inserting images from a database on a FlexCel report is simple, just
insert a blank image and name it as \<\#table.field\>. All the
complexity is handled by FlexCel. But when you need more options, there
are always things you can do.

## Concepts

- Using the [Image Size](~/guides/reports-tag-reference.md#image-size) (**\<\#IMGSIZE(Zoom, AspectRatio)\>**) tag. This tag only works
  when written on an image name, and allows you to define which size
  the inserted image will have. Use this tag only if the image
  dimension changes on the database. If all images are the same size
  (most common scenario) just set the size of the image at design
  time, as it is faster.

- Using an Alias on the config sheet. As the image name has a small
  length, we defined the report variables **\<\#Photo\>**, **\<Photo100\>**,
  etc. on the config sheet.

- Using the **ImgPos**, **ImgFit** and **ImgDelete** tags. On the
  second sheet of this report you can see those tags in action.

- Using the [FlexCelReport.GetImageData](~/api/FlexCel.Report/FlexCelReport/GetImageData.md) event. 
  This is a last resort option. If
  you need to do some further processing on the image, you can do it
  on this event. The preferred order of option then is:

   1. If all images are the same size and on a standard format, just
   name the image as \<\#table.field\> and do nothing more.

   2. If you need to adjust dynamically the image dimensions, use
   [Image Size](~/guides/reports-tag-reference.md#image-size) tag. It can be a little slower than 1, as the image
   has to be processed to calculate its dimensions.

   3. If you need to define a custom image size, or the image is on a
   proprietary format you need to convert, use [FlexCelReport.GetImageData](~/api/FlexCel.Report/FlexCelReport/GetImageData.md) event.

## Files

### AssemblyInfo.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Reflection</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Runtime.CompilerServices</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' General Information about an assembly is controlled through the following </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' set of attributes. Change these attribute values to modify the information</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' associated with an assembly.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyTitle</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyDescription</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyConfiguration</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyCompany</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyProduct</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyCopyright</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"(c) 2002 - 2014 TMS Software"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyTrademark</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyCulture</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' Version information for an assembly consists of the following four values:</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'      Major Version</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'      Minor Version </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'      Build Number</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'      Revision</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' You can specify all the values or you can default the Revision and Build Numbers </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' by using the '*' as shown below:</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyVersion</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"6.2.1.0"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' In order to sign your assembly you must specify a key to use. Refer to the </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' Microsoft .NET Framework documentation for more information on assembly signing.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' Use the attributes below to control which key is used for signing. </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' Notes: </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'   (*) If no key is specified, the assembly is not signed.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'   (*) KeyName refers to a key that has been installed in the Crypto Service</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       Provider (CSP) on your machine. KeyFile refers to a file which contains</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       a key.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'   (*) If the KeyFile and the KeyName values are both specified, the </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       following processing occurs:</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       (1) If the KeyName can be found in the CSP, that key is used.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       (2) If the KeyName does not exist and the KeyFile does exist, the key </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'           in the KeyFile is installed into the CSP and used.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'   (*) In order to create a KeyFile, you can use the sn.exe (Strong Name) utility.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       When specifying the KeyFile, the location of the KeyFile should be</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       relative to the project output directory which is</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       %Project Directory%\obj\&#x3C;configuration>. For example, if your KeyFile is</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       located in the project directory, you would specify the AssemblyKeyFile </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       attribute as [assembly: AssemblyKeyFile("..\\..\\mykey.snk")]</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'   (*) Delay Signing is an advanced option - see the Microsoft .NET Framework</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'       documentation for more information on this.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyDelaySign</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">False</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyKeyFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyKeyName</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Form1.Designer.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Collections</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.ComponentModel</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.IO</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Reflection</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Core</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.XlsAdapter</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Report</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Demo.SharedData</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace Images</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">mainForm</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Inherits System.Windows.Forms.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Form</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> WithEvents button1 As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.Button</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> saveFileDialog1 As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.SaveFileDialog</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> label1 As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.Label</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> WithEvents btnCancel As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.Button</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;summary></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' Required designer variable.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;/summary></span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> components As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.ComponentModel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Container</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Nothing</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;summary></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' Clean up any resources being used.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;/summary></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Protected Overrides</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Dispose</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> disposing As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Boolean</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> disposing </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">				If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> components IsNot</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Nothing</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> Then</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					components.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Dispose</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">				End If</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			End If</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			MyBase.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Dispose</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">disposing</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		#Region </span><span style="color:#A31515;--shiki-dark:#CE9178">"Windows Form Designer generated code"</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;summary></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' Required method for Designer support - do not modify</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' the contents of this method with the code editor.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;/summary></span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">InitializeComponent</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">button1</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Windows.Forms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Button</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">saveFileDialog1</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Windows.Forms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SaveFileDialog</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">label1</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Windows.Forms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Label</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">btnCancel</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Windows.Forms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Button</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuspendLayout</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' button1</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Anchor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CType</span><span style="color:#000000;--shiki-dark:#D4D4D4">((System.Windows.Forms.AnchorStyles.Top Or System.Windows.Forms.AnchorStyles.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Right</span><span style="color:#000000;--shiki-dark:#D4D4D4">), System.Windows.Forms.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AnchorStyles</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BackColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.Green</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ForeColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.White</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">152</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">88</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"button1"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">112</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">23</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"GO!"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UseVisualStyleBackColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> False</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'			Me.button1.Click += New System.EventHandler(Me.button1_Click)</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' saveFileDialog1</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.saveFileDialog1.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Filter</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Excel Files|*.xls;*.xlsx;*.xlsm|Excel 97/2003|*.xls|Excel 2007|*.xlsx;*.xlsm|All files|*.*"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RestoreDirectory</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> True</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' label1</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"label1"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">288</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Different ways to include images on a report."</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' btnCancel</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Anchor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CType</span><span style="color:#000000;--shiki-dark:#D4D4D4">((System.Windows.Forms.AnchorStyles.Top Or System.Windows.Forms.AnchorStyles.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Right</span><span style="color:#000000;--shiki-dark:#D4D4D4">), System.Windows.Forms.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AnchorStyles</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BackColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">FromArgb</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CInt</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CByte</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">192</span><span style="color:#000000;--shiki-dark:#D4D4D4">)))), (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CInt</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CByte</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">)))), (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CInt</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CByte</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">)))))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">DialogResult</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Windows.Forms.DialogResult.Cancel</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ForeColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.White</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">272</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">88</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"btnCancel"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">112</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">23</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">3</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Cancel"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UseVisualStyleBackColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> False</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'			Me.btnCancel.Click += New System.EventHandler(Me.btnCancel_Click)</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' mainForm</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AutoScaleDimensions</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SizeF</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">6F</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">13F</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AutoScaleMode</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Windows.Forms.AutoScaleMode.Font</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ClientSize</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">416</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">133</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">btnCancel</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">label1</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">button1</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"mainForm"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Images"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ResumeLayout</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">False</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		#</span><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Region</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Form1.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Collections</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.ComponentModel</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.IO</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Reflection</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Core</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.XlsAdapter</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Report</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Demo.SharedData</span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace Images</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">	''' &#x3C;summary></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">	''' A report with lots of images.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">	''' &#x3C;/summary></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">mainForm</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Inherits System.Windows.Forms.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Form</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			InitializeComponent</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">button1_Click</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">) Handles button1.Click</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			AutoRun</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AutoRun</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Using ordersReport As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = SharedData.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				AddHandler ordersReport.GetImageData,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> AddressOf</span><span style="color:#000000;--shiki-dark:#D4D4D4"> ordersReport_GetImageData</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				ordersReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Date"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Now</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">				Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> DataPath </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetDirectoryName</span><span style="color:#000000;--shiki-dark:#D4D4D4">(System.Reflection.Assembly.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetExecutingAssembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">().</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">".."</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">".."</span><span style="color:#000000;--shiki-dark:#D4D4D4">) &#x26; Path.DirectorySeparatorChar</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">				If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> saveFileDialog1.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShowDialog</span><span style="color:#000000;--shiki-dark:#D4D4D4">() = System.Windows.Forms.DialogResult.OK </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					ordersReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DataPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x26; </span><span style="color:#A31515;--shiki-dark:#CE9178">"Images.template.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">					If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> MessageBox.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Show</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Do you want to open the generated file?"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"Confirm"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, MessageBoxButtons.</span><span style="color:#001080;--shiki-dark:#9CDCFE">YesNo</span><span style="color:#000000;--shiki-dark:#D4D4D4">) = System.Windows.Forms.DialogResult.Yes </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">						Process.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Start</span><span style="color:#000000;--shiki-dark:#D4D4D4">(saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">					End If</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">				End If</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">btnCancel_Click</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">) Handles btnCancel.Click</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			Close</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ordersReport_GetImageData</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Report.</span><span style="color:#001080;--shiki-dark:#9CDCFE">GetImageDataEventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			If</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> String</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Compare</span><span style="color:#000000;--shiki-dark:#D4D4D4">(e.ImageName, </span><span style="color:#A31515;--shiki-dark:#CE9178">"&#x3C;#PhotoCode>"</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#0000FF;--shiki-dark:#569CD6"> True</span><span style="color:#000000;--shiki-dark:#D4D4D4">) = </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#AF00DB;--shiki-dark:#C586C0"> Then</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">				Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RealImageData</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Byte</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = ImageUtils.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">StripOLEHeader</span><span style="color:#000000;--shiki-dark:#D4D4D4">(e.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ImageData</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#008000;--shiki-dark:#6A9955">'On access databases, images are stored with an OLE</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">				'header that we have to strip to get the real image.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">				'This is done automatically by flexcel in most cases,</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">				'but here we have the original image format.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				Using MemStream As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">MemoryStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">RealImageData</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#008000;--shiki-dark:#6A9955">'Keep stream open until bitmap has been used</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					Using bmp As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Bitmap</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">MemStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">						bmp.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">RotateFlip</span><span style="color:#000000;--shiki-dark:#D4D4D4">(RotateFlipType.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Rotate90FlipNone</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">						Using OutStream As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">MemoryStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							bmp.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Save</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">OutStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">, System.Drawing.Imaging.ImageFormat.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Png</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							e.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Width</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = bmp.Width</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							e.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Height</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = bmp.Height</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							e.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ImageData</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = OutStream.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToArray</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">						End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">					End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">				End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">			End If</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Program.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace Images</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Friend NotInheritable</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Program</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;summary></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' The main entry point for the application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">		''' &#x3C;/summary></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">STAThread</span><span style="color:#000000;--shiki-dark:#D4D4D4">></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Shared</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Main</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Application</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">EnableVisualStyles</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Application</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCompatibleTextRenderingDefault</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">False</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">			Application</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">mainForm</span><span style="color:#000000;--shiki-dark:#D4D4D4">())</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


