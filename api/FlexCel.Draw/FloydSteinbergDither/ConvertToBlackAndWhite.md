---
uid: FloydSteinbergDither.ConvertToBlackAndWhite
description: FloydSteinbergDither.ConvertToBlackAndWhite
---

# FloydSteinbergDither\.ConvertToBlackAndWhite Method

## Overloads

* [FloydSteinbergDither\.ConvertToBlackAndWhite\(Bitmap, Bitmap\)](#floydsteinbergditherconverttoblackandwhitebitmap-bitmap)
* [FloydSteinbergDither\.ConvertToBlackAndWhite\(Bitmap\)](#floydsteinbergditherconverttoblackandwhitebitmap)

# FloydSteinbergDither\.ConvertToBlackAndWhite\(Bitmap, Bitmap\)
Converts a true color image to black and white, using Floyd\-Steinberg error diffusion\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public static void ConvertToBlackAndWhite(Bitmap Source, Bitmap Result)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Source**|Bitmap|Image to convert\. Must be on Format32bppPArgb\.|
||**Result**|Bitmap|Here we will draw the converted image\. Must be Format1bppIndexed and have the same size as Source\.|


## See also

* [FloydSteinbergDither](../FloydSteinbergDither/index.md)

# FloydSteinbergDither\.ConvertToBlackAndWhite\(Bitmap\)
Converts a true color image to black and white, using Floyd\-Steinberg error diffusion\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public static Bitmap ConvertToBlackAndWhite(Bitmap Source)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Source**|Bitmap|The image we want to convert\. Must be on Format32bppPArgb|


## Returns

The converted black and white image\.

## See also

* [FloydSteinbergDither](../FloydSteinbergDither/index.md)

