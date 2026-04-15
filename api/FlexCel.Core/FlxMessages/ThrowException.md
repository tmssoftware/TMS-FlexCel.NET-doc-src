---
uid: FlxMessages.ThrowException
description: FlxMessages.ThrowException
---

# FlxMessages\.ThrowException Method

## Overloads

* [FlxMessages\.ThrowException\(CondFmtError\)](#flxmessagesthrowexceptioncondfmterror)
* [FlxMessages\.ThrowException\(FlxErr, Object\[\]\)](#flxmessagesthrowexceptionflxerr-object)
* [FlxMessages\.ThrowException\(Exception, FlxErr, Object\[\]\)](#flxmessagesthrowexceptionexception-flxerr-object)

# FlxMessages\.ThrowException\(CondFmtError\)
Throws an Exception for a conditional format error\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static void ThrowException(<a href="../CondFmtError.md">CondFmtError</a> err)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**err**|[CondFmtError](../CondFmtError.md)||


## See also

* [FlxMessages](../FlxMessages/index.md)

# FlxMessages\.ThrowException\(FlxErr, Object\[\]\)
Throws a standard FlexCelException\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static void ThrowException(<a href="../FlxErr.md">FlxErr</a> ResName, params Object[] args)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**ResName**|[FlxErr](../FlxErr.md)|Error Code\.|
|params|**args**|Object\[\]|Parameters for this error\.|


## See also

* [FlxMessages](../FlxMessages/index.md)

# FlxMessages\.ThrowException\(Exception, FlxErr, Object\[\]\)
Throws a standard FlexCelException with innerException\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static void ThrowException(Exception e, <a href="../FlxErr.md">FlxErr</a> ResName, params Object[] args)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**e**|Exception|Inner exception\.|
||**ResName**|[FlxErr](../FlxErr.md)|Error Code\.|
|params|**args**|Object\[\]|Parameters for this error\.|


## See also

* [FlxMessages](../FlxMessages/index.md)

