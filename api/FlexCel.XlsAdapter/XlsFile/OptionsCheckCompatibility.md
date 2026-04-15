---
uid: XlsFile.OptionsCheckCompatibility
description: XlsFile.OptionsCheckCompatibility
---

# XlsFile\.OptionsCheckCompatibility Property

Whether the "Check for compatibility" dialog will pop up when saving as xls in Excel 2007 or newer\.
This option only applies to Excel 2007 or newer\.


**Important:** When this option is true, Excel will refuse to enable "Autosave" and upload the files to OneDrive \(Autosave is the first option in the title bar in Excel 2019\)\. If true, you will get a message:

"How do I turn on Autosave?
Before Autosave can save your file, you need to fix the following:
This file was created in an older file format\. Please select File > Save As to update the file format\."

So in order to avoid accidentally setting this option true and preventing the Autosave function, **FlexCel will ignore this setting in xlsx files unless you also set [ExcelFile.OptionsForceUseCheckCompatibility](../../FlexCel.Core/ExcelFile/OptionsForceUseCheckCompatibility.md) to true**

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean OptionsCheckCompatibility { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

