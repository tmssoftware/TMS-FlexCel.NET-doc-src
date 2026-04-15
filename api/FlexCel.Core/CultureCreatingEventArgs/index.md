---
uid: CultureCreatingEventArgs
description: CultureCreatingEventArgs
---

# CultureCreatingEventArgs Class

Event when creating a culture\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class CultureCreatingEventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[CultureCreating&#8203;Event&#8203;Args](CultureCreatingEventArgs.md)|Creates a new instance of the event arguments with the specified parameters\.<br />|


## Properties

|Name|Description|
|---|---|
|[Culture](Culture.md)|This is the culture that will be used for the language code\.<br />This property is initialized with the culture FlexCel would set if no event was assigned\.<br />You can change the properties of this Culture or completely replace it by a cached one\.<br />|
|[LanguageCode](LanguageCode.md)|Language code for the culture we want to create\.<br />|


