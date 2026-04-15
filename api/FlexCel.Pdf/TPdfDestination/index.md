---
uid: TPdfDestination
description: TPdfDestination
---

# TPdfDestination Class

Represents a destination inside a PDF document\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public class TPdfDestination: ICloneable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TPdfDestination](TPdfDestination.md)|**Overloaded<br />**  [TPdfDestination\(Int32\)](TPdfDestination.md#tpdfdestinationtpdfdestinationint32)<br />  [TPdfDestination\(Int32, TZoomOptions\)](TPdfDestination.md#tpdfdestinationtpdfdestinationint32-tzoomoptions)<br />  [TPdfDestination\(Int32, Double, Double, Double\)](TPdfDestination.md#tpdfdestinationtpdfdestinationint32-double-double-double)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of this object\.<br />|


## Properties

|Name|Description|
|---|---|
|[PageNumber](PageNumber.md)|Page where the destination will point to\. \(1 based\)|
|[X](X.md)|X offset of the page in points from the left\. A negative number means keep the default\.<br />This value is only used if ZoomOptions is Zoom\.<br />|
|[Y](Y.md)|Y offset of the page in points from the top\. A negative number means keep the default\.<br />This value is only used if ZoomOptions is Zoom\.<br />|
|[Zoom](Zoom.md)|Zoom to show at the destination\. A negative or 0 number means keep the default\.<br />This value is only used if ZoomOptions is Zoom\.<br />|
|[ZoomOptions](ZoomOptions.md)|Zoom options for this destination\.<br />|


