---
uid: XlsFile.SetAutoRowHeight
description: XlsFile.SetAutoRowHeight
---

# XlsFile\.SetAutoRowHeight Method

Sets the current row to automatically autosize to the biggest cell or not\.


## Remarks

By default, Excel rows auto adapt their size to the font size\.
If you set the row height manually, it will remain fixed to this size until you set  AutoFit \(Menu\->Format\->Row\->AutoFit\) back\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetAutoRowHeight(Int32 row, Boolean autoRowHeight)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index \(1\-based\)|
||**autoRowHeight**|Boolean|If true, row will have autofit\.|


## See also

* [XlsFile](../XlsFile/index.md)

