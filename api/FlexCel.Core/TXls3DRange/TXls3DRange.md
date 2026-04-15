---
uid: TXls3DRange.TXls3DRange
description: TXls3DRange.TXls3DRange
---

# TXls3DRange\.TXls3DRange Constructor

## Overloads

* [TXls3DRange\.TXls3DRange](#txls3drangetxls3drange)
* [TXls3DRange\.TXls3DRange\(ExcelFile, String\)](#txls3drangetxls3drangeexcelfile-string)
* [TXls3DRange\.TXls3DRange\(Int32, Int32, Int32, Int32, Int32, Int32\)](#txls3drangetxls3drangeint32-int32-int32-int32-int32-int32)
* [TXls3DRange\.TXls3DRange\(String, Int32, Int32, Int32, Int32, Int32, Int32\)](#txls3drangetxls3drangestring-int32-int32-int32-int32-int32-int32)

# TXls3DRange\.TXls3DRange
Creates an empty 3d range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TXls3DRange()</code></pre>

## See also

* [TXls3DRange](../TXls3DRange/index.md)

# TXls3DRange\.TXls3DRange\(ExcelFile, String\)
Creates a new TXls3DRange from a range string like "Sheet1:Sheet2\!D4"

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TXls3DRange(<a href="../ExcelFile/index.md">ExcelFile</a> xls, String rangeDef)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the sheet definitions\.|
||**rangeDef**|String|String defining the name\.|


## See also

* [TXls3DRange](../TXls3DRange/index.md)

# TXls3DRange\.TXls3DRange\(Int32, Int32, Int32, Int32, Int32, Int32\)
Creates a new TXls3DRange class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TXls3DRange(Int32 aSheet1, Int32 aSheet2, Int32 aFirstRow, Int32 aFirstCol, Int32 aLastRow, Int32 aLastCol)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aSheet1**|Int32|First sheet of the range\.|
||**aSheet2**|Int32|Second sheet of the range\.|
||**aFirstRow**|Int32|First row on range\.|
||**aFirstCol**|Int32|First column on range\.|
||**aLastRow**|Int32|Last row on range\.|
||**aLastCol**|Int32|Last column on range\.|


## See also

* [TXls3DRange](../TXls3DRange/index.md)

# TXls3DRange\.TXls3DRange\(String, Int32, Int32, Int32, Int32, Int32, Int32\)
Creates a new TXls3DRange class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TXls3DRange(String aFileName, Int32 aSheet1, Int32 aSheet2, Int32 aFirstRow, Int32 aFirstCol, Int32 aLastRow, Int32 aLastCol)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aFileName**|String|Filename with the range if this range is in a linked file\.|
||**aSheet1**|Int32|First sheet of the range\.|
||**aSheet2**|Int32|Second sheet of the range\.|
||**aFirstRow**|Int32|First row on range\.|
||**aFirstCol**|Int32|First column on range\.|
||**aLastRow**|Int32|Last row on range\.|
||**aLastCol**|Int32|Last column on range\.|


## See also

* [TXls3DRange](../TXls3DRange/index.md)

