---
uid: SVGExportParameters.Workbook
description: SVGExportParameters.Workbook
---

# SVGExportParameters\.Workbook Property

Excel file that we are exporting\. Note that this is a LightClone\(\) of the original ExcelFile that was passed to the export, and might have a different active sheet\. If you need to access the file from the export action,  use this parameter and not the original ExcelFile\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public <a href="../../FlexCel.Core/ExcelFile/index.md">ExcelFile</a> Workbook { get; }</code></pre>

## See also

* [SVGExportParameters](../SVGExportParameters/index.md)

