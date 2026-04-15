---
uid: TPdfProperties.TPdfProperties
description: TPdfProperties.TPdfProperties
---

# TPdfProperties\.TPdfProperties Constructor

## Overloads

* [TPdfProperties\.TPdfProperties](#tpdfpropertiestpdfproperties)
* [TPdfProperties\.TPdfProperties\(String, String, String, String, String\)](#tpdfpropertiestpdfpropertiesstring-string-string-string-string)
* [TPdfProperties\.TPdfProperties\(String, String, String, String, String, String\)](#tpdfpropertiestpdfpropertiesstring-string-string-string-string-string)

# TPdfProperties\.TPdfProperties
Creates a new instance of the class\. All properties are set to empty\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TPdfProperties()</code></pre>

## See also

* [TPdfProperties](../TPdfProperties/index.md)

# TPdfProperties\.TPdfProperties\(String, String, String, String, String\)
Creates a new instance of the class with given properties\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TPdfProperties(String aTitle, String aAuthor, String aSubject, String aKeywords, String aCreator)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTitle**|String|Document title\.|
||**aAuthor**|String|Document author\.|
||**aSubject**|String|Document subject\.|
||**aKeywords**|String|Keywords to search on the document\.|
||**aCreator**|String|Application that created the document\.|


## See also

* [TPdfProperties](../TPdfProperties/index.md)

# TPdfProperties\.TPdfProperties\(String, String, String, String, String, String\)
Creates a new instance of the class with given properties\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public TPdfProperties(String aTitle, String aAuthor, String aSubject, String aKeywords, String aCreator, String aLanguage)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aTitle**|String|Document title\.|
||**aAuthor**|String|Document author\.|
||**aSubject**|String|Document subject\.|
||**aKeywords**|String|Keywords to search on the document\.|
||**aCreator**|String|Application that created the document\.|
||**aLanguage**|String|Language identifier specifying the natural language for the document\. This should be a standard specifier like "en\-US"\.<br /><br />Note that the language will be used by text\-to\-speech engines to read text out loud, so it is recommended to set this property\.|


## See also

* [TPdfProperties](../TPdfProperties/index.md)

