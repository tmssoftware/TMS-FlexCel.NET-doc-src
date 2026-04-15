---
uid: ExcelFile.AddGroupBox
description: ExcelFile.AddGroupBox
---

# ExcelFile\.AddGroupBox Method

## Overloads

* [ExcelFile\.AddGroupBox\(TClientAnchor, TRichString\)](#excelfileaddgroupboxtclientanchor-trichstring)
* [ExcelFile\.AddGroupBox\(TClientAnchor, TRichString, String\)](#excelfileaddgroupboxtclientanchor-trichstring-string)

# ExcelFile\.AddGroupBox\(TClientAnchor, TRichString\)
Adds a Group box to the active sheet\. Call [AddRadioButton\(TClientAnchor, TRichString\)](AddRadioButton.md#excelfileaddradiobuttontclientanchor-trichstring) to insert radio buttons inside the group box\.


## Remarks

Excel determines if a radio button is inside a group box by looking at the coordinates of both objects\.
To include a radio button inside the group box, just make sure it is entirely inside the group box\.
Object hierarchy doesn't matter here, only the positions of the group box and the radio button\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 AddGroupBox(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../TRichString/index.md">TRichString</a> text)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the group box\.|
||**text**|[TRichString](../TRichString/index.md)|Text for the group box\.|


## Returns

Object Index of the inserted group box \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AddGroupBox\(TClientAnchor, TRichString, String\)
Adds a Group box to the active sheet\. Call [AddRadioButton\(TClientAnchor, TRichString\)](AddRadioButton.md#excelfileaddradiobuttontclientanchor-trichstring) to insert radio buttons inside the group box\.


## Remarks

Excel determines if a radio button is inside a group box by looking at the coordinates of both objects\.
To include a radio button inside the group box, just make sure it is entirely inside the group box\.
Object hierarchy doesn't matter here, only the positions of the group box and the radio button\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 AddGroupBox(<a href="../TClientAnchor/index.md">TClientAnchor</a> anchor, <a href="../TRichString/index.md">TRichString</a> text, String name)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**anchor**|[TClientAnchor](../TClientAnchor/index.md)|Position for the group box\.|
||**text**|[TRichString](../TRichString/index.md)|Text for the group box\.|
||**name**|String|Name for the inserted Group box|


## Returns

Object Index of the inserted group box \(1 based\)\.

## See also

* [ExcelFile](../ExcelFile/index.md)

