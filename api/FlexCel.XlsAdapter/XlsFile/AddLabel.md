---
uid: XlsFile.AddLabel
description: XlsFile.AddLabel
---

# XlsFile\.AddLabel Method

Adds a Label to the active sheet\.


## Remarks

Excel supports 2 types of labels: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The labels added by this method are of type internal\. ActiveX labels are not supported\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddLabel(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../../FlexCel.Core/TRichString/index.md">TRichString</a> text, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the label\.|
||**text**|[TRichString](../../FlexCel.Core/TRichString/index.md)|Text for the label\.|
||**name**|String|Name of the inserted label\.|


## Returns

Object Index of the inserted listbox \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

