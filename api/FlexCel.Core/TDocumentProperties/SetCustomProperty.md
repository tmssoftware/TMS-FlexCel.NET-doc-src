---
uid: TDocumentProperties.SetCustomProperty
description: TDocumentProperties.SetCustomProperty
---

# TDocumentProperties\.SetCustomProperty Method

This method only works in **xlsx** files\. Sets a custom property with a given name\. Set the value to null or empty string to remove the property\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCustomProperty(String name, <a href="../TDocumentCustomPropertyType.md">TDocumentCustomPropertyType</a> proptype, String value, Int32 propertyId)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**name**|String|Name of the custom property you want to create or modify\.|
||**proptype**|[TDocumentCustom&#8203;Property&#8203;Type](../TDocumentCustomPropertyType.md)|Type of the property \(boolean, string, etc\.\)|
||**value**|String|Value for the property\. Note that while it is a string, it must be convertible  to the type you are specifying\. Doubles should use "\." as decimal separators\.|
||**propertyId**|Int32|Numeric Id for the property\. This value must be unique and **bigger or equal to 2**\.|


## See also

* [TDocumentProperties](../TDocumentProperties/index.md)

