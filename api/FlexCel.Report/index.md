---
uid: FlexCel.Report
description: FlexCel.Report
---

# FlexCel.Report Namespace

Components for creating Excel reports based on a template\.

## Classes

|Name|Description|
|---|---|
|[CustomizeChart&#8203;Event&#8203;Args](CustomizeChartEventArgs/index.md)|Arguments passed on [FlexCelReport.&#8203;Customize&#8203;Chart](FlexCelReport/CustomizeChart.md)|
|[FlexCelReport](FlexCelReport/index.md)|Component for creating reports on Excel based on a template\. It will read an xls file, replace tags with data read from a database or memory, and save a new file with the data\.<br />|
|[FlexCelReport&#8203;Progress](FlexCelReportProgress/index.md)|Indicates how much of the report has been generated\.<br />|
|[GenerateEventArgs](GenerateEventArgs/index.md)|Arguments passed on [FlexCelReport.&#8203;Before&#8203;Generate&#8203;Workbook](FlexCelReport/BeforeGenerateWorkbook.md), [FlexCelReport.&#8203;After&#8203;Generate&#8203;Workbook](FlexCelReport/AfterGenerateWorkbook.md), [FlexCelReport.&#8203;Before&#8203;Generate&#8203;Sheet](FlexCelReport/BeforeGenerateSheet.md) and [FlexCelReport.&#8203;After&#8203;Generate&#8203;Sheet](FlexCelReport/AfterGenerateSheet.md)|
|[GetImageData&#8203;Event&#8203;Args](GetImageDataEventArgs/index.md)|Arguments passed on [FlexCelReport.&#8203;Get&#8203;Image&#8203;Data](FlexCelReport/GetImageData.md)|
|[GetIncludeEventArgs](GetIncludeEventArgs/index.md)|Arguments passed on [FlexCelReport.&#8203;Get&#8203;Include](FlexCelReport/GetInclude.md)|
|[LoadTableEventArgs](LoadTableEventArgs/index.md)|Arguments passed on [FlexCelReport.&#8203;Load&#8203;Table](FlexCelReport/LoadTable.md)|
|[ReportTag](ReportTag/index.md)|Tags used in reports\.<br />|
|[TFieldExpressions\<&#8203;T>](TFieldExpressions/index.md)|A class to store compiled expressions to access fields in a [TLinqDataTable](TLinqDataTable/index.md)\.<br />This is faster than reading the field values with reflection\. Field expressions will be created on demand, so if you never use a field, an expression for it won't be created\.<br />|
|[TFlexCelUserFormat](TFlexCelUserFormat/index.md)|A class used to define a cell format in code, that you can call from a report\.<br />|
|[TFlexCelUserFunction](TFlexCelUserFunction/index.md)|A class used to define a FlexCel user function, that you can call from a report\.<br />|
|[TLinqDataTable\<T>](TLinqDataTable/index.md)|An implementation of a VirtualDataTable using IEnumerator and Linq\.<br />This class is abstract so to use it you should inherit from it and override the needed methods\.<br />In normal cases you won't need to override this class, as FlexCel already has an implementation of it that deals with IEnumerator tables\. Inheriting from this class is only for very special cases\.<br />|
|[TLinqDataTable&#8203;State\<&#8203;T>](TLinqDataTableState/index.md)|This class implements support for Linq queries in FlexCelReport\.<br />Inherit this class if you want to implement some non\-standard Linq query provider\.<br />For normal cases, you don't need to do anything since FlexCel already implements a descendant of this class with the default functionality\.<br />|
|[TLinqFieldDefinitions\<&#8203;T>](TLinqFieldDefinitions/index.md)|Holds a list of field definitions, used to find the fields in classes available to the report\.<br />|
|[TMasterDetailLink](TMasterDetailLink/index.md)|A parent table and a parent field used on a master\-detail relationship\.<br />|
|[TOneCellValue](TOneCellValue/index.md)|A list of TOneSectionValue\. Has a parsed version of what is on a cell\.<br />|
|[TRelation](TRelation/index.md)|A data relation between two tables\. Different from standard \.NET datarelations, this class is not tied to ADO\.NET, and allows you to specify relationships between any arbitrary VirtualDataTable objects\.<br />|
|[TSplitLink](TSplitLink/index.md)|Specifies a "Split" relation between two tables\.<br />|
|[UserTableEventArgs](UserTableEventArgs/index.md)|Arguments passed on [FlexCelReport.&#8203;User&#8203;Table](FlexCelReport/UserTable.md)|
|[VirtualDataTable](VirtualDataTable/index.md)|Base class for a table used on FlexCelReport\.<br />Inherit from this class and [VirtualDataTable&#8203;State](VirtualDataTableState/index.md) to create your custom sources of data\.<br />Make sure you read **['Appendix virtual datasets' in the Reports Developer Guide](xref:ReportsDeveloperGuide#appendix-virtual-datasets)** for more information\.<br />|
|[VirtualDataTable&#8203;State](VirtualDataTableState/index.md)|A table that corresponds to a band on the report\.<br />Make sure you read **['Appendix virtual datasets' in the Reports Developer Guide](xref:ReportsDeveloperGuide#appendix-virtual-datasets)** for more information\.<br />|


## Structures

|Name|Description|
|---|---|
|[TLookupField&#8203;Definition](TLookupFieldDefinition/index.md)|Encapsulates the data for a lookup tag in a report\.<br />|


## Interfaces

|Name|Description|
|---|---|
|[ILinqDataTable](ILinqDataTable/index.md)|Interface for generic methods in ILinqDataTable\.<br />|
|[ILinqDataTableState](ILinqDataTableState/index.md)|This interface is used by [TLinqDataTableState](TLinqDataTableState/index.md) for calling generic methods\.<br />|


## Enumerations

|Name|Description|
|---|---|
|[ApplyFormatTagEnum](ApplyFormatTagEnum.md)|Configuration strings used in applying a part of a format\. Internal use\.<br />|
|[ConfigTagEnum](ConfigTagEnum.md)|Configuration strings\. Internal use\.<br />|
|[FlexCelReport&#8203;Progress&#8203;Phase](FlexCelReportProgressPhase.md)|Phase of the report we are in\.<br />|
|[TAggregateType](TAggregateType.md)|Enumeration with the different kind of aggregations that can be done in a FlexCelReport\.<br />|
|[TDeleteEmptyBands](TDeleteEmptyBands.md)|Defines how bands will be removed when they have 0 records\.<br />|
|[TDisposeMode](TDisposeMode.md)|Indicates if FlexCel must dispose a table after it is done using it\.<br />|
|[TErrorActions](TErrorActions.md)|Enumerates what to do on different FlexCel error situations\.<br />|
|[TSqlParametersType](TSqlParametersType.md)|How the parameters for Direct SQL queries are\.<br />Change it only if your database uses positional parameters and it is not ODBC or OLEDB\.<br />|
|[TValueType](TValueType.md)|All the things we can find on a cell\.<br />|


## Delegates

|Name|Description|
|---|---|
|[CustomizeChart&#8203;Event&#8203;Handler](CustomizeChartEventHandler.md)|Delegate for CustomizeChart event\.<br />|
|[GenerateEventHandler](GenerateEventHandler.md)|Generic delegate for After/Before generate events\.<br />|
|[GetImageData&#8203;Event&#8203;Handler](GetImageDataEventHandler.md)|Delegate for GetImageData event\.<br />|
|[GetIncludeEvent&#8203;Handler](GetIncludeEventHandler.md)|Delegate for GetInclude event\.<br />|
|[LoadTableEvent&#8203;Handler](LoadTableEventHandler.md)|Delegate for LoadTable event\.<br />|
|[UserTableEvent&#8203;Handler](UserTableEventHandler.md)|Delegate for UserTable event\.<br />|


