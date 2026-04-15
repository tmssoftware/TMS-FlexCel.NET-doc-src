---
uid: FlxMessages
description: FlxMessages
---

# FlxMessages Class

FlexCel Native string Constants\. It reads the resources from the active locale, and returns the correct string\.
If your language is not supported and you feel like translating the messages, please send us a copy\. We will include it on the next FlexCel version\.


To add a new language:
1. Copy the file flxmsg\.resx to your language \(for example, flxmsg\.es\.resx to translate to Spanish\)
2. Edit the new file and change the messages\.<br />
3. Add the \.resx file to the FlexCel project





## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static class FlxMessages</code></pre>

## Methods

|Name|Description|
|---|---|
|[GetString](GetString.md)|**Overloaded<br />**  [GetString\(FlxMessage\)](GetString.md#flxmessagesgetstringflxmessage)<br />  [GetString\(CondFmtError\)](GetString.md#flxmessagesgetstringcondfmterror)<br />  [GetString\(FlxErr, Object\[\]\)](GetString.md#flxmessagesgetstringflxerr-object)<br />|
|[ThrowException](ThrowException.md)|**Overloaded<br />**  [ThrowException\(CondFmtError\)](ThrowException.md#flxmessagesthrowexceptioncondfmterror)<br />  [ThrowException\(FlxErr, Object\[\]\)](ThrowException.md#flxmessagesthrowexceptionflxerr-object)<br />  [ThrowException\(Exception, FlxErr, Object\[\]\)](ThrowException.md#flxmessagesthrowexceptionexception-flxerr-object)<br />|


