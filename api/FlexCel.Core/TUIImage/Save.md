---
uid: TUIImage.Save
description: TUIImage.Save
---

# TUIImage\.Save Method

## Overloads

* [TUIImage\.Save\(Stream, TXlsImgType\)](#tuiimagesavestream-txlsimgtype)
* [TUIImage\.Save\(String, TXlsImgType\)](#tuiimagesavestring-txlsimgtype)

# TUIImage\.Save\(Stream, TXlsImgType\)
Saves the image to a stream, in the specified format\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TXlsImgType.md">TXlsImgType</a> Save(Stream outMs, <a href="../TXlsImgType.md">TXlsImgType</a> ImgType)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**outMs**|Stream||
||**ImgType**|[TXlsImgType](../TXlsImgType.md)||


## Returns

The actual file format in which the file was saved\. It might not be possible to save in the required format, and a different one might be used\.

## See also

* [TUIImage](../TUIImage/index.md)

# TUIImage\.Save\(String, TXlsImgType\)
Saves the image to a file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TXlsImgType.md">TXlsImgType</a> Save(String fileName, <a href="../TXlsImgType.md">TXlsImgType</a> ImgType)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String||
||**ImgType**|[TXlsImgType](../TXlsImgType.md)||


## Returns

The actual file format in which the file was saved\. It might not be possible to save in the required format, and a different one might be used\.

## See also

* [TUIImage](../TUIImage/index.md)

