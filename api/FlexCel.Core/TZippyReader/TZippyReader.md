---
uid: TZippyReader.TZippyReader
description: TZippyReader.TZippyReader
---

# TZippyReader\.TZippyReader Constructor

## Overloads

* [TZippyReader\.TZippyReader](#tzippyreadertzippyreader)
* [TZippyReader\.TZippyReader\(Boolean\)](#tzippyreadertzippyreaderboolean)

# TZippyReader\.TZippyReader
Creates a new TZippyReader\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TZippyReader()</code></pre>

## See also

* [TZippyReader](../TZippyReader/index.md)

# TZippyReader\.TZippyReader\(Boolean\)
Creates a new TZippyReader specifying if the files are case\-insensitive\. Note: Zip files by default are \*not\* case insensitive, but you might need this for compatibility with wrong xlsx files where the listed file doesn't match the case of the actual file\. \(Excel opens those files fine\)\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TZippyReader(Boolean caseInsensitiveFiles)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**caseInsensitiveFiles**|Boolean|If true, files inside the zip will be treated the same ignoring the case\.<br />So README\.TXT and readme\.txt will be considered the same file\.|


## See also

* [TZippyReader](../TZippyReader/index.md)

