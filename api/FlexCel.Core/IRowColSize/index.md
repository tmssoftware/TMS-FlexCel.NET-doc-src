---
uid: IRowColSize
description: IRowColSize
---

# IRowColSize Interface

Interface for row heights and columns widths\. XlsFile implements this interface, so you can pass an XlsFile object anytime you need to pass this interface\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public interface IRowColSize;</code></pre>

## Methods

|Name|Description|
|---|---|
|[DefaultRowHeight&#8203;Visual](DefaultRowHeightVisual.md)|The default height for empty rows, in Excel internal units\. \(1/20th of a point\)\. Different from [ExcelFile.&#8203;Default&#8203;RowHeight](../ExcelFile/DefaultRowHeight.md) this property returns the actual row height as Excel will show it, considering [ExcelFile.&#8203;Default&#8203;RowHidden](../ExcelFile/DefaultRowHidden.md) and [ExcelFile.&#8203;Default&#8203;RowHeight&#8203;Automatic](../ExcelFile/DefaultRowHeightAutomatic.md)\.<br />See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.<br />|
|[GetCachedFont0](GetCachedFont0.md)|This method is used by FlexCel itself, you shouldn't call it directly\.<br />|
|[GetColWidth](GetColWidth.md)|Returns the current Column width, in Excel internal units\. \(Character width of font 0 / 256\) See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.<br />|
|[GetRowHeight](GetRowHeight.md)|Returns the current Row height, in Excel internal units\. \(1/20th of a point\) See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.<br />|
|[IsEmptyRow](IsEmptyRow.md)|True if the specified row does not have any cells, nor any format on it\.<br />In short, this row has never been used\.<br />|
|[SetCachedFont0](SetCachedFont0.md)|This method is used by FlexCel itself, you shouldn't call it directly\.<br />|


## Properties

|Name|Description|
|---|---|
|[DefaultColWidth](DefaultColWidth.md)|The default width for empty columns, in Excel internal units\. \(Character width of font 0 / 256\) See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.<br />|
|[GetDefaultFont](GetDefaultFont.md)|Returns Excel standard font for an empty cell\.<br />|
|[HeightCorrection](HeightCorrection.md)|Factor to multiply default row heights\. See remarks for a detailed explanation\.<br />|
|[ScreenScaling](ScreenScaling.md)|This property lets you specify the screen scaling that FlexCel will assume for reading xlsx files in  percent\. \(default is 100 which means 100%\)\. The values can be between 100 and 500\.<br /><br /><br />Column widths in xlsx files which don't have a fixed column width set will be different in different screen  resolutions\. So we need to know which resolution to emulate in order to read those files correctly\.<br />You will probably want to leave this property to the default value of 100, but you can change it if needed\.<br /><br /><br />[...[more]](ScreenScaling.md)|
|[ShowFormulaText](ShowFormulaText.md)|When true, the formula text will be displayed instead of the formula value\. You can also set this option with [ExcelFile.&#8203;Sheet&#8203;Options](../ExcelFile/SheetOptions.md) This property can work in different windows depending on the value of [ExcelFile.&#8203;Active&#8203;Window](../ExcelFile/ActiveWindow.md)|
|[WidthCorrection](WidthCorrection.md)|Factor to multiply default column widths\. See remarks for a detailed explanation\.<br />|


