---
uid: VirtualCellEndReadingEventHandler
description: VirtualCellEndReadingEventHandler
---

# VirtualCellEndReadingEventHandler Delegate

Delegate for virtual cell reads\. This delegate is called after the full file has been read\.


## Syntax

**Namespace:** [FlexCel.Core](index.md)

<pre><code class="lang-cs hljs">public delegate void VirtualCellEndReadingEventHandler(Object sender, <a href="VirtualCellEndReadingEventArgs/index.md">VirtualCellEndReadingEventArgs</a> e)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sender**|Object|Excel file that has been loaded\. At the time this event is called, it is fully loaded\.|
||**e**|[VirtualCellEnd&#8203;Reading&#8203;Event&#8203;Args](VirtualCellEndReadingEventArgs/index.md)|Arguments for the event\.|


