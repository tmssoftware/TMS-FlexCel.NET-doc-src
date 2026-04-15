---
uid: FlxMessages.GetString
description: FlxMessages.GetString
---

# FlxMessages\.GetString Method

## Overloads

* [FlxMessages\.GetString\(FlxMessage\)](#flxmessagesgetstringflxmessage)
* [FlxMessages\.GetString\(CondFmtError\)](#flxmessagesgetstringcondfmterror)
* [FlxMessages\.GetString\(FlxErr, Object\[\]\)](#flxmessagesgetstringflxerr-object)

# FlxMessages\.GetString\(FlxMessage\)
Returns a string from the FlxMessage enumeration\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String GetString(<a href="../FlxMessage.md">FlxMessage</a> ResName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**ResName**|[FlxMessage](../FlxMessage.md)|Message code\.|


## Returns

Associated string\.

## See also

* [FlxMessages](../FlxMessages/index.md)

# FlxMessages\.GetString\(CondFmtError\)
Returns a string from the CondFmtError enumeration\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String GetString(<a href="../CondFmtError.md">CondFmtError</a> ResName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**ResName**|[CondFmtError](../CondFmtError.md)|Message code\.|


## Returns

Associated string\.

## See also

* [FlxMessages](../FlxMessages/index.md)

# FlxMessages\.GetString\(FlxErr, Object\[\]\)
Returns a string based on the FlxErr enumerator, formatted with args\.
This method is used to get an Exception error message\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String GetString(<a href="../FlxErr.md">FlxErr</a> ResName, params Object[] args)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**ResName**|[FlxErr](../FlxErr.md)|Error Code\.|
|params|**args**|Object\[\]|Parameters for this error\.|


## See also

* [FlxMessages](../FlxMessages/index.md)

