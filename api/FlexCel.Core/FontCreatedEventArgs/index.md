---
uid: FontCreatedEventArgs
description: FontCreatedEventArgs
---

# FontCreatedEventArgs Class

Arguments passed in FontCreated events\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class FontCreatedEventArgs: <a href="../FontCreationEventArgs/index.md">FontCreationEventArgs</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[FontCreatedEventArgs](FontCreatedEventArgs.md)|Creates a new instance of the event arguments with the specified parameters\.<br />|


## Properties

|Name|Description|
|---|---|
|[IsModified](IsModified.md)|Returns true if any properties of the class were modified since the class was created\.<br />|
|[OriginalFontName](OriginalFontName.md)|Name of the font we were trying to create\. This property is readonly, to change it change [FontCreation&#8203;Event&#8203;Args.&#8203;Font&#8203;Name](../FontCreationEventArgs/FontName.md) instead\.<br />|
|[SubstitutedFontName](SubstitutedFontName.md)|Name of the final font as decided by the operating system\. Note that some operating systems might return the same name as the original font even if they used a substitute font under the hood\.<br />In those platforms we can't know a font has been substituted\.<br />|


