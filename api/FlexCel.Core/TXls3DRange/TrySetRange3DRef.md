---
uid: TXls3DRange.TrySetRange3DRef
description: TXls3DRange.TrySetRange3DRef
---

# TXls3DRange\.TrySetRange3DRef Method

Tries to set the value of the 3d range based on the string that defines the range in A1 notation\. If the name can't be set, no data is modified and this method returns false\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Boolean TrySetRange3DRef(<a href="../ExcelFile/index.md">ExcelFile</a> xls, String rangeDef)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|ExcelFile where the range is defined\.|
||**rangeDef**|String|String that defines the range, like for example "=\[Sheet2:Sheet3\]\!A1:A3|


## See also

* [TXls3DRange](../TXls3DRange/index.md)

