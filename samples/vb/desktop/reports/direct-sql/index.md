---
uid: Direct_SQL-VB.Net_/_Desktop_/_20.Reports
description: Direct_SQL-VB.Net_/_Desktop_/_20.Reports
---


# Direct SQL (VB.Net / Desktop / 20.Reports)

> [!Note]
> This demo is available in your FlexCel installation at ***&lt;FlexCel Install Folder>*\\samples\\vb\\VS2026\\Desktop\\20\.Reports\\92\.Direct SQL** and also at [https:&#8203;//&#8203;github.&#8203;com/&#8203;tmssoftware/&#8203;TMS-&#8203;FlexCel.&#8203;NET-&#8203;demos/&#8203;tree/&#8203;master/&#8203;vb/&#8203;VS2026/&#8203;Desktop/&#8203;Modules/&#8203;20.&#8203;Reports/&#8203;92.&#8203;Direct SQL](https://github\.com/tmssoftware/TMS\-FlexCel\.NET\-demos/tree/master/vb/VS2026/Desktop/Modules/20\.Reports/92\.Direct%20SQL)


## Overview


In normal FlexCel reports, you create the data layer in code and the
template in Excel. This allows your user to easily modify the
presentation layer with Excel and without needing to modify the code.

While this is a very good choice for most reports (as the data layer
does not change much, and the presentation does), sometimes you might
want to allow your users to directly modify the data layer from Excel.
This is when you can use [Direct SQL in templates](~/guides/reports-designer-guide.md#direct-sql-in-templates).

## Concepts

- By default, you **can\'t use Direct SQL on reports**. To be able to
  use it, you need to add a connection to the report with
  [FlexCelReport.AddConnection](~/api/FlexCel.Report/FlexCelReport/AddConnection.md) in the code.

- Allowing the final user to specify the SQL directly on the report
  might carry **big security risks**.

   1. A user might use the SQL to modify the data. For example, instead of
   a normal SQL like **\"select \* from customer\"** he might write
   **\"delete from customers\"** and erase all information. While
   FlexCel does a little validation on the SQL string, (for example
   it will not allow SQLs not starting with \"SELECT\") there are
   always ways to modify the data.

   2. A user might get access to data you don\'t intend him to. For
   example, he might know the user passwords are on the table
   \"Users\" and use an existing unrelated report to get the data
   from this table.

- To keep your application secure, it is recommended that:

-   You give **Read Only** access rights to the connection you add to
    the report, and **only give access to the tables the report needs
    to use**

-   You **enable Direct SQL** on cases **where you can control the
    templates**. For example on a web application (where the templates
    are always on the server) or a GUI App where templates are kept on
    a server. Or, of course, if you don\'t care about the data because
    it is not important, or the customer has administrator access to
    all the database anyway.

-   Do **not use Encrypted templates** to give security to the system.
    While this can give some extra security, encrypted xls files can
    be cracked with tools available in Internet.

- To use Direct SQL on the templates, you write **SQL(connection,
  sqlstring)** on the \"Source name\" column in the config sheet.

- **You can\'t use expressions inside an SQL statement**. The
  \"sqlstring\" you pass as parameter to the SQL() command will not
  allow any expression replacement. Again, **this is a security
  decision** to avoid **SQL Injection attacks.** (If you don\'t know
  what this is, you can search for \"SQL injection\" in Internet to
  get a more in-depth description of the problem)

- As you can\'t use expressions inside the SQL, you need to be able to
  pass parameters to it. **To pass a parameter to the SQL:**

- In SQL databases you can normally use two types of parameters: **positional** (\"?\") and
  **named** (\"\@param\" or \":param\"). On order to keep your
  templates database-independent, **FlexCel Templates will always use named
  parameters starting with \"@\"**. Even if you are accessing ODBC,
  you should write \"SELECT \* from table where field = \@field\"
  and never \"SELECT \* from table where field = ?\" in the
  template. The only supported syntax in templates is "@" parameters; FlexCel will convert the parameters to what's needed when calling the actual SQL.

- You then can set the parameters in the code, by using
  [FlexCelReport.AddSqlParameter](~/api/FlexCel.Report/FlexCelReport/AddSqlParameter.md) This is not database
  independent, and you need to add the correct type of parameter for
  the actual database here.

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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Resources</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Globalization</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Core</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.XlsAdapter</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Report</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace DirectSQL</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">	Partial </span><span style="color:#0000FF;--shiki-dark:#569CD6">Public Class </span><span style="color:#000000;--shiki-dark:#D4D4D4">mainForm</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">		Inherits System.Windows.Forms.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Form</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> WithEvents button1 As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.Button</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> saveFileDialog1 As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.SaveFileDialog</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> label1 As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.Label</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> WithEvents btnCancel As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.Button</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> startDate As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.DateTimePicker</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> label2 As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.Label</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		Private</span><span style="color:#000000;--shiki-dark:#D4D4D4"> endDate As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.Windows.Forms.DateTimePicker</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">startDate</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Windows.Forms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">DateTimePicker</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">label2</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Windows.Forms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Label</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">endDate</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Windows.Forms.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">DateTimePicker</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SuspendLayout</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' button1</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Anchor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CType</span><span style="color:#000000;--shiki-dark:#D4D4D4">((System.Windows.Forms.AnchorStyles.Top Or System.Windows.Forms.AnchorStyles.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Right</span><span style="color:#000000;--shiki-dark:#D4D4D4">), System.Windows.Forms.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AnchorStyles</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BackColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.Green</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ForeColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.White</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.button1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">104</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">136</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"A demo on how to use direct SQL on a report. "</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' btnCancel</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Anchor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CType</span><span style="color:#000000;--shiki-dark:#D4D4D4">((System.Windows.Forms.AnchorStyles.Top Or System.Windows.Forms.AnchorStyles.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Right</span><span style="color:#000000;--shiki-dark:#D4D4D4">), System.Windows.Forms.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AnchorStyles</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">BackColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">FromArgb</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CInt</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CByte</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">192</span><span style="color:#000000;--shiki-dark:#D4D4D4">)))), (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CInt</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CByte</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">)))), (</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CInt</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CByte</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">)))))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">DialogResult</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Windows.Forms.DialogResult.Cancel</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ForeColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Drawing.Color.White</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">224</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">136</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"btnCancel"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">112</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">23</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">3</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Cancel"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.btnCancel.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UseVisualStyleBackColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> False</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">'			Me.btnCancel.Click += New System.EventHandler(Me.btnCancel_Click)</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' startDate</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.startDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Format</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Windows.Forms.DateTimePickerFormat.Short</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.startDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">80</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.startDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"startDate"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.startDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">144</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">20</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.startDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">4</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.startDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Value</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1996</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">15</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">55</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' label2</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label2.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">24</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">56</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label2.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"label2"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label2.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">224</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">16</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label2.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">5</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.label2.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Get orders between:"</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' endDate</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.endDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Format</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Windows.Forms.DateTimePickerFormat.Short</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.endDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Point</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">192</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">80</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.endDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"endDate"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.endDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">144</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">20</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.endDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">TabIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">6</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.endDate.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Value</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1997</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' mainForm</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">			' </span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AutoScaleDimensions</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SizeF</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">6F</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">13F</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AutoScaleMode</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = System.Windows.Forms.AutoScaleMode.Font</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ClientSize</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#000000;--shiki-dark:#D4D4D4">System.Drawing.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Size</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">368</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">182</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">endDate</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">label2</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">startDate</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">btnCancel</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">label1</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.Controls.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Add</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">button1</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"mainForm"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Me.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Text</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"Direct SQL"</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Resources</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports System.Globalization</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Core</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.XlsAdapter</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Report</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Imports FlexCel.Demo.SharedData</span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace DirectSQL</span></span>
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
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">			Using genericReport As</span><span style="color:#0000FF;--shiki-dark:#569CD6"> New </span><span style="color:#795E26;--shiki-dark:#DCDCAA">FlexCelReport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">True</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">				Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> genericAdapter </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">IDbDataAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = SharedData.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetDataAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				Try</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					genericReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"ReportCaption"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"Sales by Country and Employee"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					genericReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddConnection</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Northwind"</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> genericAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">, CultureInfo.</span><span style="color:#001080;--shiki-dark:#9CDCFE">CurrentCulture</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">					'In OleDb the parameters are positional, you don't really need to name them when creating them.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">					'But when you are using an SQL Server connection, you *need*</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">					'to specify the parameter name ("@StartDate") and make it equal to "@" + the name</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">					'of the parameter. It is recommended that you always specify the name, even in OleDb connections.</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">					'Also, we are not going to create the parameters directly here (using new SqlCeParameter(...).</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">					'We are going to centralize all data access for the demos in SharedData, so we can change it and change all demos.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					genericReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddSqlParameter</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"StartDate"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, SharedData.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateParameter</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"@StartDate"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, startDate.Value.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">					genericReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddSqlParameter</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"EndDate"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, SharedData.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateParameter</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"@EndDate"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, endDate.Value.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Date</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">					Dim</span><span style="color:#001080;--shiki-dark:#9CDCFE"> DataPath </span><span style="color:#000000;--shiki-dark:#D4D4D4">As </span><span style="color:#267F99;--shiki-dark:#4EC9B0">String</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(Path.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetDirectoryName</span><span style="color:#000000;--shiki-dark:#D4D4D4">(System.Reflection.Assembly.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetExecutingAssembly</span><span style="color:#000000;--shiki-dark:#D4D4D4">().</span><span style="color:#001080;--shiki-dark:#9CDCFE">Location</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">".."</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">".."</span><span style="color:#000000;--shiki-dark:#D4D4D4">) &#x26; Path.DirectorySeparatorChar</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">					If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> saveFileDialog1.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ShowDialog</span><span style="color:#000000;--shiki-dark:#D4D4D4">() = System.Windows.Forms.DialogResult.OK </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">						genericReport.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Run</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">DataPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x26; </span><span style="color:#A31515;--shiki-dark:#CE9178">"Direct SQL.template.xls"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">						If</span><span style="color:#000000;--shiki-dark:#D4D4D4"> MessageBox.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Show</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Do you want to open the generated file?"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"Confirm"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, MessageBoxButtons.</span><span style="color:#001080;--shiki-dark:#9CDCFE">YesNo</span><span style="color:#000000;--shiki-dark:#D4D4D4">) = System.Windows.Forms.DialogResult.Yes </span><span style="color:#AF00DB;--shiki-dark:#C586C0">Then</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">							Process.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Start</span><span style="color:#000000;--shiki-dark:#D4D4D4">(saveFileDialog1.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">						End If</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">					End If</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">				Finally</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">					CType</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">genericAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span><span style="color:#001080;--shiki-dark:#9CDCFE"> IDisposable</span><span style="color:#000000;--shiki-dark:#D4D4D4">).</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Dispose</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">				End</span><span style="color:#000000;--shiki-dark:#D4D4D4"> Try</span></span>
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


### Program.vb

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">Namespace DirectSQL</span></span>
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


