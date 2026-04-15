---
uid: GetIncludeEventArgs.GetIncludeEventArgs
description: GetIncludeEventArgs.GetIncludeEventArgs
---

# GetIncludeEventArgs\.GetIncludeEventArgs Constructor

Creates a new Argument\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public GetIncludeEventArgs(<a href="../../FlexCel.Core/ExcelFile/index.md">ExcelFile</a> aExcelFile, String aFileName, Byte[] aIncludeData)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aExcelFile**|[ExcelFile](../../FlexCel.Core/ExcelFile/index.md)|The ExcelFile that has the report doing the include\.|
||**aFileName**|String|File that we are trying to include\.|
||**aIncludeData**|Byte\[\]|The included file as an array of bytes\. If you return null, the file will be searched on disk\.|


## See also

* [GetIncludeEventArgs](../GetIncludeEventArgs/index.md)

