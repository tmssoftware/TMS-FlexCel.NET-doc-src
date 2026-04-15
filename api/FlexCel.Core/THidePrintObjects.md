---
uid: THidePrintObjects
description: THidePrintObjects
---

# THidePrintObjects Enumeration

Enumeration defining which objects should not be printed or exported to PDF\. You can 'or' more than one option together\.
For example, to not print images and not comments, you should specify: THidePrintObjects\.Images \| THidePrintOption\.Comments

## Syntax

**Namespace:** [FlexCel.Core](index.md)

## Members

|Name|Value|Description|
|---|---|---|
|None|0|Print and Export everything\.<br />|
|Images|1|Do not print or export images to pdf\.<br />|
|Comments|2|Do not export Comments to pdf\. Note that if the Excel file is configured to print "Comments as displayed" then those comments will be exported as images even if this option is false\. Use THidePrintObjects\.Images to control those comments, as they are considered images\. Or just set [ExcelFile.PrintComments](ExcelFile/PrintComments.md) to be something different than "Comments as displayed"\.<br />|
|Hyperlynks|4|Do not export Hyperlinks to pdf\.<br />|
|Headers|8|Do not print or export to pdf the Headers\.<br />|
|Footers|16|Do not print or export to pdf the Footers\.<br />|
|HeadersAndFooters|24|Do not export headers nor footers\. This is the same as specifying TPrintOptions\.Headers and TPrintOptions\.Footers\.<br />|
|PageBreaks|32|Do not export page breaks\. This property only applies to html exports\.<br />|


