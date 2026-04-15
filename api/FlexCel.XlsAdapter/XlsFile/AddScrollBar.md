---
uid: XlsFile.AddScrollBar
description: XlsFile.AddScrollBar
---

# XlsFile\.AddScrollBar Method

Adds a ScrollBar to the active sheet\.


## Remarks

Excel supports 2 types of ScrollBars: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The ScrollBars added by this method are of type internal\. ActiveX ScrollBars are not supported\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddScrollBar(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, String name, <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> linkedCell, <a href="../../FlexCel.Core/TSpinProperties/index.md">TSpinProperties</a> spinProps)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the ScrollBar\.|
||**name**|String|Name of the inserted ScrollBar\.|
||**linkedCell**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|Cell that will be linked to the ScrollBar\. Set this to null to not link any cell\.|
||**spinProps**|[TSpinProperties](../../FlexCel.Core/TSpinProperties/index.md)|Properties for the ScrollBar\.|


## Returns

Object Index of the inserted ScrollBar \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

