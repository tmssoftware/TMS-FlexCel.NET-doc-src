---
uid: TMimeWriter.QEncode
description: TMimeWriter.QEncode
---

# TMimeWriter\.QEncode Method

Returns the Q\-encode of a string, used in the MIME Headers\.  //RFC 2047

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String QEncode(String s, <a href="../TQEncodeMetaInfo.md">TQEncodeMetaInfo</a> addMetaInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**s**|String|String to encode|
||**addMetaInfo**|[TQEncodeMetaInfo](../TQEncodeMetaInfo.md)|Defines if to add the string  "=?charset?encoding?" will be appended at the begining, and "?=" at the end\.|


## See also

* [TMimeWriter](../TMimeWriter/index.md)

