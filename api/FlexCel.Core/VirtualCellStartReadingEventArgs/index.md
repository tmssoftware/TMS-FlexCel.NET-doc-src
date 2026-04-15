---
uid: VirtualCellStartReadingEventArgs
description: VirtualCellStartReadingEventArgs
---

# VirtualCellStartReadingEventArgs Class

Arguments passed in the event\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class VirtualCellStartReadingEventArgs: EventArgs</code></pre>

## Constructors

|Name|Description|
|---|---|
|[VirtualCellStart&#8203;Reading&#8203;Event&#8203;Args](VirtualCellStartReadingEventArgs.md)|Creates a new instance\.<br />|


## Properties

|Name|Description|
|---|---|
|[NextSheet](NextSheet.md)|This is the next sheet that will be read by FlexCel\. You can change it to start reading the file by a different sheet, or set it to empty or null to finish reading the file\.<br />|
|[SheetNames](SheetNames.md)|A list with all the sheets available in the file\.<br />|


