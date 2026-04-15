---
uid: TDocumentCustomProperty.TDocumentCustomProperty
description: TDocumentCustomProperty.TDocumentCustomProperty
---

# TDocumentCustomProperty\.TDocumentCustomProperty Constructor

## Overloads

* [TDocumentCustomProperty\.TDocumentCustomProperty\(String, String, Int32, String, TDocumentCustomPropertyType, String\)](#tdocumentcustompropertytdocumentcustompropertystring-string-int32-string-tdocumentcustompropertytype-string)
* [TDocumentCustomProperty\.TDocumentCustomProperty\(String, String, Int32, String, TDocumentCustomPropertyType, String, String\)](#tdocumentcustompropertytdocumentcustompropertystring-string-int32-string-tdocumentcustompropertytype-string-string)

# TDocumentCustomProperty\.TDocumentCustomProperty\(String, String, Int32, String, TDocumentCustomPropertyType, String\)
Creates a new instance of this object\. Don't call this overload if PropType is Unknown, since  in that case you also need to specify PropTypeStr

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TDocumentCustomProperty(String aName, String aFmtId, Int32 aPId, String aLinkTarget, <a href="../TDocumentCustomPropertyType.md">TDocumentCustomPropertyType</a> aPropType, String aValue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aName**|String|See [Name](Name.md)\.|
||**aFmtId**|String|See [FmtId](FmtId.md)\.|
||**aPId**|Int32|See [PId](PId.md)\.|
||**aLinkTarget**|String|See [LinkTarget](LinkTarget.md)\.|
||**aPropType**|[TDocumentCustom&#8203;Property&#8203;Type](../TDocumentCustomPropertyType.md)|See [PropType](PropType.md)\.|
||**aValue**|String|See [Value](Value.md)\.|


## See also

* [TDocumentCustomProperty](../TDocumentCustomProperty/index.md)

# TDocumentCustomProperty\.TDocumentCustomProperty\(String, String, Int32, String, TDocumentCustomPropertyType, String, String\)
Creates a new instance of this object\. Call this overload if PropType is Unknown, since  in that case you also need to specify PropTypeStr

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TDocumentCustomProperty(String aName, String aFmtId, Int32 aPId, String aLinkTarget, <a href="../TDocumentCustomPropertyType.md">TDocumentCustomPropertyType</a> aPropType, String aValue, String aPropTypeStr)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aName**|String|See [Name](Name.md)\.|
||**aFmtId**|String|See [FmtId](FmtId.md)\.|
||**aPId**|Int32|See [PId](PId.md)\.|
||**aLinkTarget**|String|See [LinkTarget](LinkTarget.md)\.|
||**aPropType**|[TDocumentCustom&#8203;Property&#8203;Type](../TDocumentCustomPropertyType.md)|See [PropType](PropType.md)\.|
||**aValue**|String|See [Value](Value.md)\.|
||**aPropTypeStr**|String|See [PropTypeStr](PropTypeStr.md)\.|


## See also

* [TDocumentCustomProperty](../TDocumentCustomProperty/index.md)

