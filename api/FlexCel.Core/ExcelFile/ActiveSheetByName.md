---
uid: ExcelFile.ActiveSheetByName
description: ExcelFile.ActiveSheetByName
---

# ExcelFile\.ActiveSheetByName Property

The sheet where we are working on, referred by name instead of by index\.
To change the active sheet name, use [SheetName](SheetName.md)

## Remarks

Setting the active sheet will also set the selected sheet in the file, except when the object is a light clone \([LightClone](LightClone.md)\) For lightcloned object, the selected file won't change\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String ActiveSheetByName { get; set; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

