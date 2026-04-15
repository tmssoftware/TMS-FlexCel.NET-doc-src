---
uid: XlsFile.SheetZoom
description: XlsFile.SheetZoom
---

# XlsFile\.SheetZoom Property

Reads/Writes the zoom of the current sheet\. Note that this property refers to the zoom in the current page view mode\.
If you are for example in Page Break Preview mode, this would be the zoom for Page Break Preview\. You can change of page view mode and the zoom for all of the modes with [ExcelFile.SheetView](../../FlexCel.Core/ExcelFile/SheetView.md) This property can work in different windows depending on the value of [ExcelFile.ActiveWindow](../../FlexCel.Core/ExcelFile/ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 SheetZoom { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

