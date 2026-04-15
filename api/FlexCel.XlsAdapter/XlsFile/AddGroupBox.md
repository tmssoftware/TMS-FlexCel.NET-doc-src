---
uid: XlsFile.AddGroupBox
description: XlsFile.AddGroupBox
---

# XlsFile\.AddGroupBox Method

Adds a Group box to the active sheet\. Call [ExcelFile.AddRadioButton\(TClientAnchor, TRichString\)](../../FlexCel.Core/ExcelFile/AddRadioButton.md#excelfileaddradiobuttontclientanchor-trichstring) to insert radio buttons inside the group box\.


## Remarks

Excel determines if a radio button is inside a group box by looking at the coordinates of both objects\.
To include a radio button inside the group box, just make sure it is entirely inside the group box\.
Object hierarchy doesn't matter here, only the positions of the group box and the radio button\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddGroupBox(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> text, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the group box\.|
||**text**|[TRichString](../../FlexCel.Core/TRichString/index.md)|Text for the group box\.|
||**name**|String|Name for the inserted Group box|


## Returns

Object Index of the inserted group box \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

