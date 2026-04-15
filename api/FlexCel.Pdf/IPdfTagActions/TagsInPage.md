---
uid: IPdfTagActions.TagsInPage
description: IPdfTagActions.TagsInPage
---

# IPdfTagActions\.TagsInPage Method

This event will be called after each page is completed, and allows you to specify the tags for the page\.
All tags in the page should be defined here\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public abstract void TagsInPage(Int32 pageNumber, <a href="../IPdfPageTagger/index.md">IPdfPageTagger</a> tagger)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**pageNumber**|Int32|Page that we are currently exporting\.|
||**tagger**|[IPdfPageTagger](../IPdfPageTagger/index.md)|Object for setting up the tags\.|


## See also

* [IPdfTagActions](../IPdfTagActions/index.md)

