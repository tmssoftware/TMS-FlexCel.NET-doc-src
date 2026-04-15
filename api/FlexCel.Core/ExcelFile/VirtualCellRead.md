---
uid: ExcelFile.VirtualCellRead
description: ExcelFile.VirtualCellRead
---

# ExcelFile\.VirtualCellRead Event

If you assign this event FlexCel will not load the file into memory when opening a file, allowing you to  open very big files using little memory\. This event will be called for every value read from the file, and then  the value will be discarded, instead of loaded into memory\. Look at ['Virtual mode' in the Performance Guide](xref:PerformanceGuide#virtual-mode) for more information\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../VirtualCellReadEventHandler.md">VirtualCellReadEventHandler</a> VirtualCellRead</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

