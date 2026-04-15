---
uid: SheetSelectorEntryEventArgs.LinkNeedsEscaping
description: SheetSelectorEntryEventArgs.LinkNeedsEscaping
---

# SheetSelectorEntryEventArgs\.LinkNeedsEscaping Property

If true \(the default\) the link you provide in [Link](Link.md) is not escaped and will be escaped by FlexCel\.
So for example, the link "http://my site" will be escaped to "http://my%20site"\.
If the link you provided was already escaped, then set this variable to false\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean LinkNeedsEscaping { get; set; }</code></pre>

## See also

* [SheetSelectorEntryEventArgs](../SheetSelectorEntryEventArgs/index.md)

