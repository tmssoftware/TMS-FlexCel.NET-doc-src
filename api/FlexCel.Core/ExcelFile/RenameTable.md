---
uid: ExcelFile.RenameTable
description: ExcelFile.RenameTable
---

# ExcelFile\.RenameTable Method

Renames an existing table to a new name, renaming also all references to that table\. Note that the final name of the table might not be the name you specified in newName, if newName already existed\. You need to check the result of this method to know the actual name which the table was renamed to\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String RenameTable(String existingName, String newName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**existingName**|String|Existing name of the table\.|
||**newName**|String|New name of the table\.|


## Returns

The actual new name of the table\. It might be different from newName if newName already existed in the file\.

## See also

* [ExcelFile](../ExcelFile/index.md)

