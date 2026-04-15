---
uid: ExcelFile.HasVPageBreak
description: ExcelFile.HasVPageBreak
---

# ExcelFile\.HasVPageBreak Method

True if the sheet has a Manual Vertical page break on the column\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Boolean HasVPageBreak(Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column to check<br />Note that column can be 0, and this would mean a page break before column 1\. \(which Excel will ignore\)|


## See also

* [ExcelFile](../ExcelFile/index.md)

