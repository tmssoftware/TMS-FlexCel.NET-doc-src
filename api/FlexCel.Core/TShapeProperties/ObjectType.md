---
uid: TShapeProperties.ObjectType
description: TShapeProperties.ObjectType
---

# TShapeProperties\.ObjectType Property

Type of object\. Note that this is not the same as [ShapeType](ShapeType.md)\.
A comment might have a ShapeType = TShapeType\.Rectangle, but its object type is TObjectType\.Comment\.
A rectangle Autoshape will also have ShapeType=TShapeType\.Rectangle, but its ObjectType will be TObjectType\.Rectangle\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TObjectType.md">TObjectType</a> ObjectType { get; set; }</code></pre>

## See also

* [TShapeProperties](../TShapeProperties/index.md)

