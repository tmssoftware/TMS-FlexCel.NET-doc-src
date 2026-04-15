---
uid: XlsFile.OptionsForceUseCheckCompatibility
description: XlsFile.OptionsForceUseCheckCompatibility
---

# XlsFile\.OptionsForceUseCheckCompatibility Property

When the option [ExcelFile.OptionsCheckCompatibility](../../FlexCel.Core/ExcelFile/OptionsCheckCompatibility.md) is true, Excel will refuse to austosave the file\.
To avoid a confusing situation where Excel refuses to autosave the file and shows a vague warning about an "older file format", [ExcelFile.OptionsCheckCompatibility](../../FlexCel.Core/ExcelFile/OptionsCheckCompatibility.md) is ignored by FlexCel\.



In order to force FlexCel to save [ExcelFile.OptionsCheckCompatibility](../../FlexCel.Core/ExcelFile/OptionsCheckCompatibility.md) to the file \(thus disabling the "Autosave" function\) you need to set this property to true besides [ExcelFile.OptionsCheckCompatibility](../../FlexCel.Core/ExcelFile/OptionsCheckCompatibility.md)\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean OptionsForceUseCheckCompatibility { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

