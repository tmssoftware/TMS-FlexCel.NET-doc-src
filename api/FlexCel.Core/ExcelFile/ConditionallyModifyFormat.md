---
uid: ExcelFile.ConditionallyModifyFormat
description: ExcelFile.ConditionallyModifyFormat
---

# ExcelFile\.ConditionallyModifyFormat Method

## Overloads

* [ExcelFile\.ConditionallyModifyFormat\(TFlxFormat, Int32, Int32, TDrawingConditionalFormat\)](#excelfileconditionallymodifyformattflxformat-int32-int32-tdrawingconditionalformat)
* [ExcelFile\.ConditionallyModifyFormat\(TFlxFormat, Int32, Int32, Boolean, TDrawingConditionalFormat\)](#excelfileconditionallymodifyformattflxformat-int32-int32-boolean-tdrawingconditionalformat)

# ExcelFile\.ConditionallyModifyFormat\(TFlxFormat, Int32, Int32, TDrawingConditionalFormat\)
Modifies the format of the specified cell if it has a conditional format active\.
Returns a modified format with the applied conditional format if there was any change, null otherwise\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TFlxFormat/index.md">TFlxFormat</a> ConditionallyModifyFormat(<a href="../TFlxFormat/index.md">TFlxFormat</a> format, Int32 row, Int32 col, out <a href="../TDrawingConditionalFormat/index.md">TDrawingConditionalFormat</a> extraInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**format**|[TFlxFormat](../TFlxFormat/index.md)|Original format of the cell\.|
||**row**|Int32|Row of the cell \(1 based\)|
||**col**|Int32|Column of the cell \(1 based\)|
|out|**extraInfo**|[TDrawingConditional&#8203;Format](../TDrawingConditionalFormat/index.md)|Extra information about the format of the cell, like if it has to draw an icon or a databar\.|


## Returns

If the format is modified by a conditional format, it returns the new format\.
If there are no changes returns null, to avoid creating new instances of TFlxFormat\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.ConditionallyModifyFormat\(TFlxFormat, Int32, Int32, Boolean, TDrawingConditionalFormat\)
Modifies the format of the specified cell if it has a conditional format active\.
Returns a modified format with the applied conditional format if there was any change, null otherwise\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TFlxFormat/index.md">TFlxFormat</a> ConditionallyModifyFormat(<a href="../TFlxFormat/index.md">TFlxFormat</a> format, Int32 row, Int32 col, Boolean includeTables, out <a href="../TDrawingConditionalFormat/index.md">TDrawingConditionalFormat</a> extraInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**format**|[TFlxFormat](../TFlxFormat/index.md)|Original format of the cell\.|
||**row**|Int32|Row of the cell \(1 based\)|
||**col**|Int32|Column of the cell \(1 based\)|
||**includeTables**|Boolean|If true and the cell is inside a table, the format for the table will be also taken in account\.|
|out|**extraInfo**|[TDrawingConditional&#8203;Format](../TDrawingConditionalFormat/index.md)|Extra information about the format of the cell, like if it has to draw an icon or a databar\.|


## Returns

If the format is modified by a conditional format, it returns the new format\.
If there are no changes returns null, to avoid creating new instances of TFlxFormat\.

## See also

* [ExcelFile](../ExcelFile/index.md)

