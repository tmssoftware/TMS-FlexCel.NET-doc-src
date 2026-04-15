---
uid: ExcelFile.AddSpinner
description: ExcelFile.AddSpinner
---

# ExcelFile\.AddSpinner Method

Adds a Spinner to the active sheet\.


## Remarks

Excel supports 2 types of spinners: ActiveX and internal \(In Excel you would add them from the "ActiveX" and "Forms" toolbars respectively\)
The spinners added by this method are of type internal\. ActiveX spinners are not supported\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 AddSpinner(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, String name, <a href="../TCellAddress/index.md">TCellAddress</a> linkedCell, <a href="../TSpinProperties/index.md">TSpinProperties</a> spinProps)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the spinner\.|
||**name**|String|Name of the inserted spinner\.|
||**linkedCell**|[TCellAddress](../TCellAddress/index.md)|Cell that will be linked to the spinner\. Set this to null to not link any cell\.|
||**spinProps**|[TSpinProperties](../TSpinProperties/index.md)|Properties for the spinner\.|


## Returns

Object Index of the inserted spinner \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

