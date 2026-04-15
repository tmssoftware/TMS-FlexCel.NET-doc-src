---
uid: GetBookmarkInformationEventHandler
description: GetBookmarkInformationEventHandler
---

# GetBookmarkInformationEventHandler Delegate

This event will happen each time a PDF bookmark is automatically added by FlexCel\. You can use it to customize the bookmark, for example change the font color or style\.


## Syntax

**Namespace:** [FlexCel.Render](index.md)

<pre><code class="lang-cs hljs">public delegate void GetBookmarkInformationEventHandler(Object sender, <a href="GetBookmarkInformationArgs/index.md">GetBookmarkInformationArgs</a> e)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sender**|Object||
||**e**|[GetBookmarkInformation&#8203;Args](GetBookmarkInformationArgs/index.md)||


