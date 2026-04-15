---
uid: FlxDateTime.ToISO8601Local
description: FlxDateTime.ToISO8601Local
---

# FlxDateTime\.ToISO8601Local Method

Returns a date formatted as ISO8601 from an OLE Automation Date\. It won't convert to UTC time, but use local times instead\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static String ToISO8601Local(Double OADate, Boolean Dates1904)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**OADate**|Double|Serial number for the date\.|
||**Dates1904**|Boolean|True if using 1904 as start date\. Excel for windows normally uses 1900\.|


## See also

* [FlxDateTime](../FlxDateTime/index.md)

