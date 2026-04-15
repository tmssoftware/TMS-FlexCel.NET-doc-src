---
uid: VirtualCellStartReadingEventHandler
description: VirtualCellStartReadingEventHandler
---

# VirtualCellStartReadingEventHandler Delegate

Delegate for virtual cell reads\. It is called before we start reading the file, but after sheet names are known\.


## Syntax

**Namespace:** [FlexCel.Core](index.md)

<pre><code class="lang-cs hljs">public delegate void VirtualCellStartReadingEventHandler(Object sender, <a href="VirtualCellStartReadingEventArgs/index.md">VirtualCellStartReadingEventArgs</a> e)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sender**|Object|Excel file from where we are reading\. Remember that the file is not fully loaded when this event is called, so you are not likely to be able to use this parameter\.|
||**e**|[VirtualCellStart&#8203;Reading&#8203;Event&#8203;Args](VirtualCellStartReadingEventArgs/index.md)|Arguments for the event\.|


