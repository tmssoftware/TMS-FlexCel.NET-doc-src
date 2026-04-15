---
uid: TZippyWriter
description: TZippyWriter
---

# TZippyWriter Class

Simple class for writing to a zip file\. It can compress on the fly as you are generating the file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TZippyWriter: IDisposable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TZippyWriter](TZippyWriter.md)|Creates a new TZippyWriter object\.<br />|


## Methods

|Name|Description|
|---|---|
|[Add](Add.md)|**Overloaded<br />**  [Add\(String\)](Add.md#tzippywriteraddstring)<br />  [Add\(String, TCompressionMode\)](Add.md#tzippywriteraddstring-tcompressionmode)<br />  [Add\(String, DateTime, TCompressionMode\)](Add.md#tzippywriteraddstring-datetime-tcompressionmode)<br />|
|[AddFile](AddFile.md)|Adds an existing file to the zip file\.<br />|
|[AddStream](AddStream.md)|Adds an existing stream to the zip file\. Note that this method will add the data of an existing stream,  if you want to get a stream where you can write data and it will be added on the fly to the zip file, use [Add\(&#8203;String\)](Add.md#tzippywriteraddstring) instead\.<br />|
|[Close](Close.md)|Finalizes the zip file, by writing the final headers\. **You normally don't need to call this method**, since it will be called automatically when you destroy the object\.<br />|
|[CreateZip](CreateZip.md)|**Overloaded<br />**  [CreateZip\(String\)](CreateZip.md#tzippywritercreatezipstring)<br />  [CreateZip\(Stream, Boolean\)](CreateZip.md#tzippywritercreatezipstream-boolean)<br />|
|[Dispose](Dispose.md)|**Overloaded<br />**  [Dispose](Dispose.md#tzippywriterdispose)<br />  [Dispose\(Boolean\)](Dispose.md#tzippywriterdisposeboolean)<br />|
|[GetCompressionMode](GetCompressionMode.md)|Returns the compression mode for a file name\. This method is used when you don't specify a compression mode or it is cmAutomatic\.<br />|


