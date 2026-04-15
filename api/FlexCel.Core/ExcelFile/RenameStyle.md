---
uid: ExcelFile.RenameStyle
description: ExcelFile.RenameStyle
---

# ExcelFile\.RenameStyle Method

Renames an existing style\. Note that this might be a user\-defined style, you can't rename built\-in styles\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void RenameStyle(String oldName, String newName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**oldName**|String|Name of the existing style in the workbook\.|
||**newName**|String|New name for the style\. It must not exist\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

