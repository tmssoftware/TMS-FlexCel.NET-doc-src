---
uid: TPartialExportState.SaveCss
description: TPartialExportState.SaveCss
---

# TPartialExportState\.SaveCss Method

## Overloads

* [TPartialExportState\.SaveCss\(TextWriter\)](#tpartialexportstatesavecsstextwriter)
* [TPartialExportState\.SaveCss\(TextWriter, Boolean\)](#tpartialexportstatesavecsstextwriter-boolean)

# TPartialExportState\.SaveCss\(TextWriter\)
Use this method to output the CSS information on this object to the header of an HTML page\. If you are using en external StyleSheet, this method will output a link to it, or if you are using an internal one it will output the actual classes\.
This overload will write the classes inside a \<style> tag\. To avoid writing the style tags, use the overload [SaveCss\(TextWriter, Boolean\)](SaveCss.md#tpartialexportstatesavecsstextwriter-boolean)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void SaveCss(TextWriter writer)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**writer**|TextWriter|Writer where you are going to write the information\.|


## See also

* [TPartialExportState](../TPartialExportState/index.md)

# TPartialExportState\.SaveCss\(TextWriter, Boolean\)
Use this method to output the CSS information on this object to the header of an HTML page\. If you are using en external StyleSheet, this method will output a link to it, or if you are using an internal one it will output the actual classes\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void SaveCss(TextWriter writer, Boolean includeStyleDefinition)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**writer**|TextWriter|Writer where you are going to write the information\.|
||**includeStyleDefinition**|Boolean|If true, the css classes will be inside a \<style> tag\. If false, only the actual classes will be written\. This parameter has no effect if the StyleSheet is external\.|


## See also

* [TPartialExportState](../TPartialExportState/index.md)

