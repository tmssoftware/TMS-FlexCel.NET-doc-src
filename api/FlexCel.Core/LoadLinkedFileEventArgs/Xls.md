---
uid: LoadLinkedFileEventArgs.Xls
description: LoadLinkedFileEventArgs.Xls
---

# LoadLinkedFileEventArgs\.Xls Property

Use this parameter to return the ExcelFile that corresponds with [FileName](FileName.md)\.  If you return null here, it means that the file was not found and it will result in \#REF errors in the formulas that reference that file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../ExcelFile/index.md">ExcelFile</a> Xls { get; set; }</code></pre>

## See also

* [LoadLinkedFileEventArgs](../LoadLinkedFileEventArgs/index.md)

