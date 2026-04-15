---
uid: XlsFile.DeleteHPageBreak
description: XlsFile.DeleteHPageBreak
---

# XlsFile\.DeleteHPageBreak Method

Deletes all manual page breaks at row\. If there is no manual page break on row, this method will do nothing\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void DeleteHPageBreak(Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row where to delete the Page break\.<br /><br />Note that row can be 0, and this would mean a page break before row 1\. \(which Excel will ignore\)|


## See also

* [XlsFile](../XlsFile/index.md)

