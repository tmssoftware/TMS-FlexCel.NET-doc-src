---
uid: XlsFile.HasHPageBreak
description: XlsFile.HasHPageBreak
---

# XlsFile\.HasHPageBreak Method

True if the sheet has a Manual Horizontal page break on the row\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean HasHPageBreak(Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row to check\.<br /><br />Note that row can be 0, and this would mean a page break before row 1\. \(which Excel will ignore\)|


## See also

* [XlsFile](../XlsFile/index.md)

