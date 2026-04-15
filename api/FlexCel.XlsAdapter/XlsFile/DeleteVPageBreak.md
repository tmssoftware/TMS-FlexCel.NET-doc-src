---
uid: XlsFile.DeleteVPageBreak
description: XlsFile.DeleteVPageBreak
---

# XlsFile\.DeleteVPageBreak Method

Deletes all manual page breaks at col\. If there is no manual page break on col, this method will do nothing\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void DeleteVPageBreak(Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column where to delete the Page break\.<br /><br />Note that col can be 0, and this would mean a page break before column 1\. \(which Excel will ignore\)|


## See also

* [XlsFile](../XlsFile/index.md)

