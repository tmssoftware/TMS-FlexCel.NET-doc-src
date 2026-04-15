---
uid: ExcelFile.VirtualCellStartReading
description: ExcelFile.VirtualCellStartReading
---

# ExcelFile\.VirtualCellStartReading Event

When in virtual mode \([VirtualCellRead](VirtualCellRead.md) is assigned\) this event will be called after the sheet names have been read, but before starting to read the cells\. You can use  this event to know how many sheets you are reading\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../VirtualCellStartReadingEventHandler.md">VirtualCellStartReadingEventHandler</a> VirtualCellStartReading</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

