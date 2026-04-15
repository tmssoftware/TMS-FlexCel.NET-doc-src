---
uid: Entity_Framework_Reports-VB.Net_/_Desktop_/_20.Reports
description: Entity_Framework_Reports-VB.Net_/_Desktop_/_20.Reports
---


# Using Entity Framework datasources (VB.Net / Desktop / 20.Reports)

> [!Note]
> This demo is available in your FlexCel installation at ***&lt;FlexCel Install Folder>*\\samples\\vb\\VS2026\\Desktop\\20\.Reports\\24\.Entity Framework Reports** and also at [https:&#8203;//&#8203;github.&#8203;com/&#8203;tmssoftware/&#8203;TMS-&#8203;FlexCel.&#8203;NET-&#8203;demos/&#8203;tree/&#8203;master/&#8203;vb/&#8203;VS2026/&#8203;Desktop/&#8203;Modules/&#8203;20.&#8203;Reports/&#8203;24.&#8203;Entity Framework Reports](https://github\.com/tmssoftware/TMS\-FlexCel\.NET\-demos/tree/master/vb/VS2026/Desktop/Modules/20\.Reports/24\.Entity%20Framework%20Reports)


## Overview


> [!Note]
> 
> To run this example, you need to have SQL Server (LocalDB) installed.
> For this reason, and because it uses NuGet, this demo doesn't run from
> MainDemo. You need to open this solution and run it alone.


While you can use any generic IQueryable\<T\> object as a source of
reports, here we provide a concrete example of redoing the \"range
reports\" demo using Entity Framework.

## Concepts

- Entity Framework reports should be run inside a **serializable** or
  **snapshot** transaction. While snapshot transactions are
  preferred as they won\'t block other users from changing the data
  while the report is running, in this example we use serializable
  (Because LocalDB doesn\'t support snapshot)

- Here we have an implicit relationship between categories and
  products, so we don't need to add an explicit one. The report
  will just work.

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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyCopyright</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#001080;--shiki-dark:#9CDCFE">Assembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#795E26;--shiki-dark:#DCDCAA">AssemblyVersion</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"1.0.*"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span></span>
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


### Category.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Category</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Products</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Product</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CategoryID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CategoryName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Description</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Picture</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Byte</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Products</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Product</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Customer.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Customer</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Orders</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">CustomerDemographics</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> CustomerDemographic</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CustomerID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CompanyName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ContactName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ContactTitle</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">City</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Region</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">PostalCode</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Country</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Phone</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Fax</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Orders</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CustomerDemographics</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> CustomerDemographic</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### CustomerDemographic.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">CustomerDemographic</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CustomerTypeID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CustomerDesc</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Employee.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Employee</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Employees1</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Employee</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Orders</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Territories</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Territory</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">EmployeeID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">LastName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">FirstName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Title</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">TitleOfCourtesy</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">BirthDate</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HireDate</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">City</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Region</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">PostalCode</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Country</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HomePhone</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Extension</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Photo</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Byte</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Notes</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ReportsTo</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">PhotoPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Employees1</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Employee</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Employee1</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Employee</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Orders</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Territories</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Territory</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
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
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.saveFileDialog1.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Filter</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Excel Files|*.xls"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RestoreDirectory</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> True</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' label1</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"label1"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">272</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Press ""GO"" to create a database Report."</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Entity Framework Reports"</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Transactions</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Configuration</span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">	''' &#x3C;summary></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">	''' Summary description for Form1.</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Using ordersReport As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">True</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">				Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> DataPath </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetDirectoryName</span><span style="color:#000000;--shiki-dark:#D4D4D4">(System.Reflection.Assembly.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetExecutingAssembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">().</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">".."</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">".."</span><span style="color:#000000;--shiki-dark:#D4D4D4">) &#x26; Path.DirectorySeparatorChar</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				ordersReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Date"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Now</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				Using Northwind As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">northwndEntities</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					ordersReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Categories"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, Northwind.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Categories</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					ordersReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddTable</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Products"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, Northwind.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Products</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">					If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> saveFileDialog1.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShowDialog</span><span style="color:#000000;--shiki-dark:#D4D4D4">() = System.Windows.Forms.DialogResult.OK </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">						Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> transactionOptions </span><span style="color:#000000;--shiki-dark:#D4D4D4">As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">TransactionOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">						transactionOptions.</span><span style="color:#001080;--shiki-dark:#9CDCFE">IsolationLevel</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Transactions.IsolationLevel.Serializable </span><span style="color:#008000;--shiki-dark:#6A9955">'it would be better to sue Snapshot here, but it isn't supported by SQL Sever CE</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">						Using transactionScope As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">TransactionScope</span><span style="color:#000000;--shiki-dark:#D4D4D4">(TransactionScopeOption.Required,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> transactionOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							ordersReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DataPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x26; </span><span style="color:#A31515;--shiki-dark:#CE9178">"Entity Framework Reports.template.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							transactionScope.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Complete</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">						End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">						If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> MessageBox.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Show</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Do you want to open the generated file?"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"Confirm"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, MessageBoxButtons.</span><span style="color:#001080;--shiki-dark:#9CDCFE">YesNo</span><span style="color:#000000;--shiki-dark:#D4D4D4">) = System.Windows.Forms.DialogResult.Yes </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							Process.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Start</span><span style="color:#000000;--shiki-dark:#D4D4D4">(saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">						End If</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">					End If</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">				End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Using</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">btnCancel_Click</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> sender As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Object</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> e As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">EventArgs</span><span style="color:#000000;--shiki-dark:#D4D4D4">) Handles btnCancel.Click</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">			Close</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### ModelNorthwind.Context.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Data.Entity.Infrastructure</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Data.Entity</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">northwndEntities</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Inherits DbContext</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			MyBase.</span><span style="color:#0000FF;--shiki-dark:#569CD6">New</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"name=northwndEntities"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Protected Overrides</span><span style="color:#0000FF;--shiki-dark:#569CD6"> Sub </span><span style="color:#795E26;--shiki-dark:#DCDCAA">OnModelCreating</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ByVal</span><span style="color:#000000;--shiki-dark:#D4D4D4"> modelBuilder As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbModelBuilder</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Throw</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">UnintentionalCodeFirstException</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Categories</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Category</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CustomerDemographics</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> CustomerDemographic</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Customers</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Employees</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Employee</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Order_Details</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order_Detail</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Orders</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Products</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Product</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Regions</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Region</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Shippers</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Shipper</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Suppliers</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Supplier</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Territories</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">DbSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Territory</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### ModelNorthwind.Designer.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' T4 code generation is enabled for model ''. </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' To enable legacy code generation, change the value of the 'Code Generation Strategy' designer</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' property to 'Legacy ObjectContext'. This property is available in the Properties Window when the model</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' is open in the designer.</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' If no context and entity classes have been generated, it may be because you created an empty model but</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' have not yet chosen which version of Entity Framework to use. To generate a context class and entity</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' classes for your model, open the model in the designer, right-click on the designer surface, and</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' select 'Update Model from Database...', 'Generate Database from Model...', or 'Add Code Generation</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' Item...'.</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### ModelNorthwind.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Order.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Order</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Order_Details</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order_Detail</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">OrderID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CustomerID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">EmployeeID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">OrderDate</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">RequiredDate</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShippedDate</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipVia</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Freight</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Decimal</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipAddress</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipCity</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipRegion</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipPostalCode</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipCountry</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Customer</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Customer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Employee</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Employee</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Order_Details</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order_Detail</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Shipper</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Shipper</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Order_Detail.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Order_Detail</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">OrderID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ProductID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">UnitPrice</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Decimal</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Quantity</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Short</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Discount</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Single</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Order</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Product</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Product</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Product.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Product</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Order_Details</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order_Detail</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ProductID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ProductName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">SupplierID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CategoryID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">QuantityPerUnit</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">UnitPrice</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Decimal</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">UnitsInStock</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Short</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">UnitsOnOrder</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Short</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ReorderLevel</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Short</span><span style="color:#000000;--shiki-dark:#D4D4D4">?</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Discontinued</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Boolean</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Category</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Category</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Order_Details</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order_Detail</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Supplier</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Supplier</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Program.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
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


### Region.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Region</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Territories</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Territory</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">RegionID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">RegionDescription</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Territories</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Territory</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Shipper.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Shipper</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Orders</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShipperID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CompanyName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Phone</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Orders</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Order</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Supplier.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Supplier</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Products</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Product</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">SupplierID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">CompanyName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ContactName</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">ContactTitle</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Address</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">City</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Region</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">PostalCode</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Country</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Phone</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Fax</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HomePage</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Products</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Product</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


### Territory.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     This code was generated from a template.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file may cause unexpected behavior in your application.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'     Manual changes to this file will be overwritten if the code is regenerated.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">' &#x3C;/auto-generated></span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'------------------------------------------------------------------------------</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace EntityFrameworkReports</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">Territory</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2214:DoNotCallOverridableMethodsInConstructors"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Sub New</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Employees</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">HashSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Employee</span><span style="color:#000000;--shiki-dark:#D4D4D4">)()</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		End Sub</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">TerritoryID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">TerritoryDescription</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">RegionID</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Integer</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Region</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">Region</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		&#x3C;System.Diagnostics.CodeAnalysis.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuppressMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Microsoft.Usage"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"CA2227:CollectionPropertiesShouldBeReadOnly"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)></span><span style="color:#001080;--shiki-dark:#9CDCFE"> _</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Public</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Overridable Property </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Employees</span><span style="color:#000000;--shiki-dark:#D4D4D4">() As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">ICollection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Of</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Employee</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">	End Class</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Namespace</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


