---
uid: ExcelFile.AddLabel
description: ExcelFile.AddLabel
---

# ExcelFile\.AddLabel Method

Adds a Label to the active sheet\.


## Remarks

Excel supports 2 types of labels: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The labels added by this method are of type internal\. ActiveX labels are not supported\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 AddLabel(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../TRichString/index.md">TRichString</a> text, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the label\.|
||**text**|[TRichString](../TRichString/index.md)|Text for the label\.|
||**name**|String|Name of the inserted label\.|


## Returns

Object Index of the inserted listbox \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

