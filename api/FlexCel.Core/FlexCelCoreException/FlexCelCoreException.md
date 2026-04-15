---
uid: FlexCelCoreException.FlexCelCoreException
description: FlexCelCoreException.FlexCelCoreException
---

# FlexCelCoreException\.FlexCelCoreException Constructor

## Overloads

* [FlexCelCoreException\.FlexCelCoreException](#flexcelcoreexceptionflexcelcoreexception)
* [FlexCelCoreException\.FlexCelCoreException\(String\)](#flexcelcoreexceptionflexcelcoreexceptionstring)
* [FlexCelCoreException\.FlexCelCoreException\(String, FlxErr\)](#flexcelcoreexceptionflexcelcoreexceptionstring-flxerr)
* [FlexCelCoreException\.FlexCelCoreException\(String, Exception\)](#flexcelcoreexceptionflexcelcoreexceptionstring-exception)
* [FlexCelCoreException\.FlexCelCoreException\(String, FlxErr, Exception\)](#flexcelcoreexceptionflexcelcoreexceptionstring-flxerr-exception)

# FlexCelCoreException\.FlexCelCoreException
Creates a new FlexCelCoreException

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public FlexCelCoreException()</code></pre>

## See also

* [FlexCelCoreException](../FlexCelCoreException/index.md)

# FlexCelCoreException\.FlexCelCoreException\(String\)
Creates a new FlexCelCoreException with an error message\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public FlexCelCoreException(String message)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message|


## See also

* [FlexCelCoreException](../FlexCelCoreException/index.md)

# FlexCelCoreException\.FlexCelCoreException\(String, FlxErr\)
Creates a new FlexCelCoreException with an error message and an exception code\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public FlexCelCoreException(String message, <a href="../FlxErr.md">FlxErr</a> aErrorCode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message|
||**aErrorCode**|[FlxErr](../FlxErr.md)|Error code of the exception\.|


## See also

* [FlexCelCoreException](../FlexCelCoreException/index.md)

# FlexCelCoreException\.FlexCelCoreException\(String, Exception\)
Creates a nested Exception\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public FlexCelCoreException(String message, Exception inner)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message\.|
||**inner**|Exception|Inner Exception\.|


## See also

* [FlexCelCoreException](../FlexCelCoreException/index.md)

# FlexCelCoreException\.FlexCelCoreException\(String, FlxErr, Exception\)
Creates a nested Exception\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public FlexCelCoreException(String message, <a href="../FlxErr.md">FlxErr</a> aErrorCode, Exception inner)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**message**|String|Error Message\.|
||**aErrorCode**|[FlxErr](../FlxErr.md)|Error code of the exception\.|
||**inner**|Exception|Inner Exception\.|


## See also

* [FlexCelCoreException](../FlexCelCoreException/index.md)

