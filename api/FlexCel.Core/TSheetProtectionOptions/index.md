---
uid: TSheetProtectionOptions
description: TSheetProtectionOptions
---

# TSheetProtectionOptions Class

Options for protecting a sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public sealed class TSheetProtectionOptions</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TSheetProtection&#8203;Options](TSheetProtectionOptions.md)|**Overloaded<br />**  [TSheetProtectionOptions](TSheetProtectionOptions.md#tsheetprotectionoptionstsheetprotectionoptions)<br />  [TSheetProtectionOptions\(Boolean\)](TSheetProtectionOptions.md#tsheetprotectionoptionstsheetprotectionoptionsboolean)<br />  [TSheetProtectionOptions\(TProtectionType\)](TSheetProtectionOptions.md#tsheetprotectionoptionstsheetprotectionoptionstprotectiontype)<br />|


## Properties

|Name|Description|
|---|---|
|[CellFormatting](CellFormatting.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[ColumnFormatting](ColumnFormatting.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[Contents](Contents.md)|Sheet contents are protected|
|[DeleteColumns](DeleteColumns.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[DeleteRows](DeleteRows.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[EditAutoFilters](EditAutoFilters.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[EditPivotTables](EditPivotTables.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[InsertColumns](InsertColumns.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[InsertHyperlinks](InsertHyperlinks.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[InsertRows](InsertRows.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[Objects](Objects.md)|If TRUE, objects on the sheet are protected\. Note that this setting behaves like [Scenarios](Scenarios.md) and opposite from all the rest\.<br />In the other settings, FALSE means that the setting is protected, TRUE that the setting can be changed\.<br />|
|[RowFormatting](RowFormatting.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[Scenarios](Scenarios.md)|If TRUE, scenarios on the sheet are protected\. Note that this setting behaves like [Objects](Objects.md) and opposite from all the rest\.<br />In the other settings, FALSE means that the setting is protected, TRUE that the setting can be changed\.<br />|
|[SelectLockedCells](SelectLockedCells.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[SelectUnlockedCells](SelectUnlockedCells.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|
|[SortCellRange](SortCellRange.md)|If TRUE, users are allowed to change this setting\. Set it to FALSE to disable this property\. Only on Excel >= XP\.|


