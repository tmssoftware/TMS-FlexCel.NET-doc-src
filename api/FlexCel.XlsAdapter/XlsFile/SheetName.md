---
uid: XlsFile.SheetName
description: XlsFile.SheetName
---

# XlsFile\.SheetName Property

Reads and changes the name of the active sheet\. To switch to another sheet by its name, use [ExcelFile.ActiveSheetByName](../../FlexCel.Core/ExcelFile/ActiveSheetByName.md)

## Remarks

This name must be unique in the file\. It can be up to 31 characters long, and it can't contain the characters "/", "\\", "?", "\[", "\]", "\*" or ":"





## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override String SheetName { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

