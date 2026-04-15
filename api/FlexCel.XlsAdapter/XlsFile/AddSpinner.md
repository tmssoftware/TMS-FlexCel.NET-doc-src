---
uid: XlsFile.AddSpinner
description: XlsFile.AddSpinner
---

# XlsFile\.AddSpinner Method

Adds a Spinner to the active sheet\.


## Remarks

Excel supports 2 types of spinners: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The spinners added by this method are of type internal\. ActiveX spinners are not supported\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 AddSpinner(<a href="../../FlexCel.Core/TClientAnchor/index.md">TClientAnchor</a> anchor, String name, <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> linkedCell, <a href="../../FlexCel.Core/TSpinProperties/index.md">TSpinProperties</a> spinProps)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../../FlexCel.Core/TClientAnchor/index.md)|Position for the spinner\.|
||**name**|String|Name of the inserted spinner\.|
||**linkedCell**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|Cell that will be linked to the spinner\. Set this to null to not link any cell\.|
||**spinProps**|[TSpinProperties](../../FlexCel.Core/TSpinProperties/index.md)|Properties for the spinner\.|


## Returns

Object Index of the inserted spinner \(1 based\)\.

## See also

* [XlsFile](../XlsFile/index.md)

