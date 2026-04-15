---
uid: TUIColor
description: TUIColor
---

# TUIColor Structure

Represents a color used to draw in a canvas \(gdi\+, wpf, etc\) in a way that is independent of the drawing framework\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TUIColor</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TUIColor](TUIColor.md)|Creates a new color with the ARGB components\.<br />|


## Methods

|Name|Description|
|---|---|
|[FromArgb](FromArgb.md)|**Overloaded<br />**  [FromArgb\(Int32, TUIColor\)](FromArgb.md#tuicolorfromargbint32-tuicolor)<br />  [FromArgb\(Int32, Int32, Int32\)](FromArgb.md#tuicolorfromargbint32-int32-int32)<br />  [FromArgb\(Int32, Int32, Int32, Int32\)](FromArgb.md#tuicolorfromargbint32-int32-int32-int32)<br />|
|[ToArgb](ToArgb.md)|Gets the 32 bit ARGB color from this structure\.<br />|


## Properties

|Name|Description|
|---|---|
|[A](A.md)|Alpha component, between 0 and 255\.<br />|
|[B](B.md)|Blue component, between 0 and 255|
|[Empty](Empty.md)|Returns an empty color\. This color isn't valid\.<br />|
|[G](G.md)|Green component, between 0 and 255|
|[IsEmpty](IsEmpty.md)|Returns true if this color is the same as [Empty](Empty.md)|
|[IsNamedColor](IsNamedColor.md)|This method returns always false, TUIColor doesn't support named colors\.<br />|
|[R](R.md)|Red component, between 0 and 255\.<br />|


