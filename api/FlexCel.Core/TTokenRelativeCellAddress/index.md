---
uid: TTokenRelativeCellAddress
description: TTokenRelativeCellAddress
---

# TTokenRelativeCellAddress Class

A single cell address in the same sheet or to other sheet\. It handles a reference relative to the current cell\. So a reference in Cell A4 of RowOffset = \-1 and ColOffset = 3 would mean the cell D3\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TTokenRelativeCellAddress: <a href="../TToken/index.md">TToken</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TTokenRelative&#8203;Cell&#8203;Address](TTokenRelativeCellAddress.md)|Creates a new relative cell address token\.<br />|


## Properties

|Name|Description|
|---|---|
|[ColOffset](ColOffset.md)|The number of columns after or before the current column\. It might be negative\.<br />|
|[ExternalBookName](ExternalBookName.md)|File where the reference points to, when this is a reference to other file\. Empty or null if the reference is to the same file\.<br />|
|[RowOffset](RowOffset.md)|The number of rows after or before the current row\. It might be negative\.<br />|
|[Sheet](Sheet.md)|Sheet where the reference points to\. Empty or null if the reference points to the same sheet\.<br />|


