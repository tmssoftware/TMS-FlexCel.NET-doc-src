---
uid: TPrinterDriverSettings
description: TPrinterDriverSettings
---

# TPrinterDriverSettings Class

Printer specific settings\. It is a byte array with a Win32 DEVMODE struct\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TPrinterDriverSettings</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TPrinterDriver&#8203;Settings](TPrinterDriverSettings.md)|Creates a new instance of a TPrinterDriver&#8203;Settings class, with a COPY of aData|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true if two instances have the same data\.<br />|
|[GetData](GetData.md)|The current printer data as a byte stream\. The first 2 bytes are the operating system \(0=windows\) and the rest is a Win32 DEVMODE struct\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for this instance\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if both objects are equal\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|
|[Inequality](op_Inequality.md)|Returns true if both objects do not have the same value\.<br />Note this is for backwards compatibility, this is a class and not immutable, so this method should return true if references are different\. But that would break old code\.<br />|


