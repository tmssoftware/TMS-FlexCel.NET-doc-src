---
uid: TDocumentCustomProperty
description: TDocumentCustomProperty
---

# TDocumentCustomProperty Structure

Encapsulates a custom property of an Excel file\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public struct TDocumentCustomProperty</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TDocumentCustom&#8203;Property](TDocumentCustomProperty.md)|**Overloaded<br />**  [TDocumentCustomProperty\(String, String, Int32, String, TDocumentCustomPropertyType, String\)](TDocumentCustomProperty.md#tdocumentcustompropertytdocumentcustompropertystring-string-int32-string-tdocumentcustompropertytype-string)<br />  [TDocumentCustomProperty\(String, String, Int32, String, TDocumentCustomPropertyType, String, String\)](TDocumentCustomProperty.md#tdocumentcustompropertytdocumentcustompropertystring-string-int32-string-tdocumentcustompropertytype-string-string)<br />|


## Methods

|Name|Description|
|---|---|
|[Equals](Equals.md)|Returns true if 2 objects have the same data\.<br />|
|[GetHashCode](GetHashCode.md)|The hashcode of the object\.<br />|


## Operators

|Name|Description|
|---|---|
|[Equality](op_Equality.md)|Returns true if 2 structures have the same values\.<br />|
|[Inequality](op_Inequality.md)|Returns true if 2 structures have different values\.<br />|


## Properties

|Name|Description|
|---|---|
|[Empty](Empty.md)|Returns an empty property|
|[FmtId](FmtId.md)|GUID for the property\. In Excel this value is always \{&#8203;D5CDD505\-&#8203;2E9C\-&#8203;101B\-&#8203;9397\-&#8203;08002B2CF9AE\} You can leave this null, in this case \{&#8203;D5CDD505\-&#8203;2E9C\-&#8203;101B\-&#8203;9397\-&#8203;08002B2CF9AE\} will be used\.<br />|
|[LinkTarget](LinkTarget.md)|Specifies the name of a bookmark in the  table or named cell from which the value of this custom document  property should be extracted\. You can normally leave this value null\.<br />|
|[Name](Name.md)|Name of the custom property\.<br />|
|[PId](PId.md)|Numeric Id for the property\. This value is for OLE compatibility and must be unique\.<br />|
|[PropType](PropType.md)|Type of the property\. Note that while you can define any variant, Excel only recognizes the types in this enumeration\.<br />|
|[PropTypeStr](PropTypeStr.md)|Used for unknown prop types, it handles the string with the name\. You shouldn't need to use this\.<br />|
|[Value](Value.md)|Value of the property\. You must ensure it is valid for the proptype\.<br />|


