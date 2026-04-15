---
uid: TShapeOptionList.AsBool
description: TShapeOptionList.AsBool
---

# TShapeOptionList\.AsBool Method

## Overloads

* [TShapeOptionList\.AsBool\(TShapeOption, Boolean\)](#tshapeoptionlistasbooltshapeoption-boolean)
* [TShapeOptionList\.AsBool\(TShapeOption, Boolean, Int32\)](#tshapeoptionlistasbooltshapeoption-boolean-int32)

# TShapeOptionList\.AsBool\(TShapeOption, Boolean\)
Returns a bool property if it exists, otherwise the default value\. This method overload automatically calculates the position in the boolean set so you don't need to specify it\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Boolean AsBool(<a href="../TShapeOption.md">TShapeOption</a> key, Boolean Default)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**key**|[TShapeOption](../TShapeOption.md)|Property Name\.|
||**Default**|Boolean|What to return if the property does not exist\.|


## See also

* [TShapeOptionList](../TShapeOptionList/index.md)

# TShapeOptionList\.AsBool\(TShapeOption, Boolean, Int32\)
Returns a bool property if it exists, otherwise the default value\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Boolean AsBool(<a href="../TShapeOption.md">TShapeOption</a> key, Boolean Default, Int32 PositionInSet)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**key**|[TShapeOption](../TShapeOption.md)|Property Name\.|
||**Default**|Boolean|What to return if the property does not exist\.|
||**PositionInSet**|Int32|Boolean properties are grouped so all properties on one set are in only one value\. So, the last bool property on the set is the first bit, and so on\. ONLY THE LAST PROPERTY ON THE SET IS PRESENT\.|


## See also

* [TShapeOptionList](../TShapeOptionList/index.md)

