---
uid: THtmlEntities.EncodeAsHtml
description: THtmlEntities.EncodeAsHtml
---

# THtmlEntities\.EncodeAsHtml Method

## Overloads

* [THtmlEntities\.EncodeAsHtml\(String, THtmlVersion, Encoding\)](#thtmlentitiesencodeashtmlstring-thtmlversion-encoding)
* [THtmlEntities\.EncodeAsHtml\(String, THtmlVersion, Encoding, TEnterStyle\)](#thtmlentitiesencodeashtmlstring-thtmlversion-encoding-tenterstyle)

# THtmlEntities\.EncodeAsHtml\(String, THtmlVersion, Encoding\)
Converts a normal string into a string that can be used inside an HTML file\. This includes converting characters to entities, replacing carriage returns by \<br> tags, replacing multiple spaces by nbsp and more\. EnterStyle is TEnterStyle\.Br if omitted\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String EncodeAsHtml(String originalString, <a href="../THtmlVersion.md">THtmlVersion</a> htmlVersion, Encoding encoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**originalString**|String|String we want to convert\.|
||**htmlVersion**|[THtmlVersion](../THtmlVersion.md)|Version of html we are targeting\. In Html 4 \<br> is valid and \<br/> is not\. In XHtml the inverse is true\.|
||**encoding**|Encoding|Code page used to encode the string\. Normally this is UTF\-8|


## See also

* [THtmlEntities](../THtmlEntities/index.md)

# THtmlEntities\.EncodeAsHtml\(String, THtmlVersion, Encoding, TEnterStyle\)
Converts a normal string into a string that can be used inside an HTML file\. This includes converting characters to entities, replacing carriage returns by \<br> tags, replacing multiple spaces by nbsp and more\. EnterStyle is TEnterStyle\.Br if omitted\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String EncodeAsHtml(String originalString, <a href="../THtmlVersion.md">THtmlVersion</a> htmlVersion, Encoding encoding, <a href="../TEnterStyle.md">TEnterStyle</a> EnterStyle)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**originalString**|String|String we want to convert\.|
||**htmlVersion**|[THtmlVersion](../THtmlVersion.md)|Version of html we are targeting\. In Html 4 \<br> is valid and \<br/> is not\. In XHtml the inverse is true\.|
||**encoding**|Encoding|Code page used to encode the string\. Normally this is UTF\-8|
||**EnterStyle**|[TEnterStyle](../TEnterStyle.md)|How to convert enters and multiple spaces in the text\.|


## See also

* [THtmlEntities](../THtmlEntities/index.md)

