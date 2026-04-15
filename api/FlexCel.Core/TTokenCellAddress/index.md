---
uid: TTokenCellAddress
description: TTokenCellAddress
---

# TTokenCellAddress Class

A single cell address in the same sheet or to other sheet\. See also TTokenCellRange, TTokenRelativeCellAddress, TTokenRelativeCellRange for other tokens that can contain addresses\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TTokenCellAddress: <a href="../TToken/index.md">TToken</a></code></pre>

## Constructors

|Name|Description|
|---|---|
|[TTokenCellAddress](TTokenCellAddress.md)|Creates a new Cell address token\.<br />|


## Properties

|Name|Description|
|---|---|
|[Address](Address.md)|Cell address where this reference points to\.<br />|
|[ExternalBookName](ExternalBookName.md)|File where the reference points to, when this is a reference to other file\. Empty or null if the reference is to the same file\.<br />|


