---
uid: TRTFRun
description: TRTFRun
---

# TRTFRun Structure

One RTF run for the text in a cell\. FirstChar is the first \(base 0\) character to apply the format, and FontIndex is the font index for the text

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TRTFRun</code></pre>

## Fields

|Name|Description|
|---|---|
|[FirstChar](FirstChar.md)|First character on the string where we will apply the font\. \(0 based\)|
|[FontIndex](FontIndex.md)|Font index for this string part\.<br />|


## Constructors

|Name|Description|
|---|---|
|[TRTFRun](TRTFRun.md)|Creates an RTFRun with the given values\.<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Determines whether two TRTFRun instances are equal\.<br />|
|[GetHashCode](GetHashCode.md)|Gets a hashcode for the TRTFRun instance\.<br />|
|[ToByteArray](ToByteArray.md)|Converts a TRTFRun array into a byte array for serialization\.<br />|
|[ToRTFRunArray](ToRTFRunArray.md)|Converts a byte array into a TRTFRun array for serialization\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Determines whether two TRTFRun instances are equal\. To be considered equal, they must have the same text **and** the same formatting\. That is, fontindex and firstchar must be equal\.<br />|
|[Inequality](op_Inequality.md)|Determines whether two TRTFRun instances are different\. To be considered equal, they must have the same text **and** the same formatting\. That is, fontindex and firstchar must be equal\.<br />|


