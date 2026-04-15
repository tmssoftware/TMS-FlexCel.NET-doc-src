---
uid: TEffectProperties
description: TEffectProperties
---

# TEffectProperties Class

A class encapsulating an effect that can be used for subtle, intense or moderate types\. This class can contain either a standard list of effects \(which you can access with [EffectLst](EffectLst.md)\) or a Directed Acyclic Graph \(DAG\)\.
One of [EffectLst](EffectLst.md) or [EffectDag](EffectDag.md) will always be null\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TEffectProperties: IComparable, IComparable&lt;<a href="../TEffectProperties/index.md">TEffectProperties</a>&gt;</code></pre>

## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of the object\.<br />|
|[CompareTo](CompareTo.md)|**Overloaded<br />**  [CompareTo\(Object\)](CompareTo.md#teffectpropertiescomparetoobject)<br />  [CompareTo\(TEffectProperties\)](CompareTo.md#teffectpropertiescomparetoteffectproperties)<br />|
|[Equals](Equals.md)|**Overloaded<br />**  [Equals\(TEffectProperties\)](Equals.md#teffectpropertiesequalsteffectproperties)<br />  [Equals\(Object\)](Equals.md#teffectpropertiesequalsobject)<br />|
|[GetHashCode](GetHashCode.md)|Returns the hashcode of the object\.<br />|


## Properties

|Name|Description|
|---|---|
|[EffectDag](EffectDag.md)|Effect encapsulated by this class when it contains a Directed Acyclic Graph of effects\. If it contains a list, this property is null ans [EffectLst](EffectLst.md) will contain the List\.<br />|
|[EffectLst](EffectLst.md)|Effect encapsulated by this class when it contains a list of effects\. If it contains a DAG, this property is null ans [EffectDag](EffectDag.md) will contain the DAG\.<br />|
|[HasEffects](HasEffects.md)|Returns true if there are any effects\.<br />|
|[IsDag](IsDag.md)|Returns true if this class contains a DAG\. When true, [EffectDag](EffectDag.md) is not null\.<br />|


