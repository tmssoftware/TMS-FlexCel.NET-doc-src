---
uid: GetIncludeEventArgs
description: GetIncludeEventArgs
---

# GetIncludeEventArgs Class

Arguments passed on [FlexCelReport.GetInclude](../FlexCelReport/GetInclude.md)

## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public class GetIncludeEventArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[GetIncludeEventArgs](GetIncludeEventArgs.md)|Creates a new Argument\.<br />|


## Properties

|Name|Description|
|---|---|
|[File](File.md)|The file with the report\.<br />|
|[FileName](FileName.md)|File we are trying to include\. you can modify it to point to other place\.<br />If the including file is a real file \(not an stream\) and FileName is relative, it will be relative to the including file path\.<br />|
|[IncludeData](IncludeData.md)|Here you can return the included file as an array of bytes\.<br />If you return null, the filename will be used to search for a file on the disk\.<br />If the including file is a real file \(not an stream\) and FileName is relative, it will be relative to the including file path\.<br />|


