---
uid: TCustomXmlPart
description: TCustomXmlPart
---

# TCustomXmlPart Class

Implements a custom XML part as described in [https://msdn.microsoft.com/en-us/library/bb608618.aspx](https://msdn.microsoft.com/en-us/library/bb608618.aspx)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TCustomXmlPart</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TCustomXmlPart](TCustomXmlPart.md)|**Overloaded<br />**  [TCustomXmlPart](TCustomXmlPart.md#tcustomxmlparttcustomxmlpart)<br />  [TCustomXmlPart\(String, String\[\]\)](TCustomXmlPart.md#tcustomxmlparttcustomxmlpartstring-string)<br />  [TCustomXmlPart\(Guid, String, String\[\]\)](TCustomXmlPart.md#tcustomxmlparttcustomxmlpartguid-string-string)<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of the object\.<br />|
|[Equals](Equals.md)|Returns true if both objects have the same contents\.<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode for the object\.<br />|


## Properties

|Name|Description|
|---|---|
|[Id](Id.md)|Id of the part\. This must be an unique identifier\.<br />|
|[Schemas](Schemas.md)|A list of schemas associated with the part\. When you set this value the array will be cloned, so you can then modify the original array and it won't modify the part\.<br />|
|[Xml](Xml.md)|Xml content of the part\.<br />|


