---
uid: XlsFile.ActiveSheetByName
description: XlsFile.ActiveSheetByName
---

# XlsFile\.ActiveSheetByName Property

The sheet where we are working on, referred by name instead of by index\.
To change the active sheet name, use [ExcelFile.SheetName](../../FlexCel.Core/ExcelFile/SheetName.md)

## Remarks

Setting the active sheet will also set the selected sheet in the file, except when the object is a light clone \([ExcelFile.LightClone](../../FlexCel.Core/ExcelFile/LightClone.md)\) For lightcloned object, the selected file won't change\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override String ActiveSheetByName { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

