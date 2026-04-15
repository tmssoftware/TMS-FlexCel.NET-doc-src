---
uid: TMimeWriter
description: TMimeWriter
---

# TMimeWriter Class

A simple class used to create MIME formatted messages\. While it does not provide much functionality, it gives enough to create simple multipart archives\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TMimeWriter</code></pre>

## Methods

|Name|Description|
|---|---|
|[AddPartHeader](AddPartHeader.md)|Adds the header for a part in a multipart Mime message\. After calling this method, you need to write your data content into the TextWriter using [WriteQuotedPrintable](WriteQuotedPrintable.md) or [WriteBase64](WriteBase64.md) and after that always call [EndPart](EndPart.md)\.<br />|
|[CreateMultiPart&#8203;Message](CreateMultiPartMessage.md)|Creates the headers for a multipart MIME file\. This must be the first method to call in order to create a MIME file\.<br />After this, you need to call [AddPartHeader](AddPartHeader.md) and start adding the parts of the message, and you **always** need to end the message by calling [EndMultiPartMessage](EndMultiPartMessage.md)\.<br />|
|[EndMultiPartMessage](EndMultiPartMessage.md)|Call this method after the last call to EndPart, to finish the MIME message\.<br />|
|[EndPart](EndPart.md)|Ends a MIME part started with [AddPartHeader](AddPartHeader.md)\.<br />|
|[QEncode](QEncode.md)|Returns the Q\-encode of a string, used in the MIME Headers\.  //RFC 2047|
|[WriteBase64](WriteBase64.md)|Writes the base64 encoding of a byte array, as defined in RFC 2045 section 6\.8 This method does not keep the state, so all binary data must be supplied at once\.<br />As an alternative you could use **System\.&#8203;Convert\.&#8203;ToBase64String\(&#8203;byte\[&#8203;\]&#8203;, int, int\)**, but this method avoids creating a temporary string, and then doubling the memory needed for the encoding\.<br />This method will also correctly split the string at 76 characters, while Convert\.ToBase64 in \.NET 1\.1 will not\. \(2\.0 added this support\)|
|[WriteQuotedPrintable](WriteQuotedPrintable.md)|Writes the Quoted Printable encoding of a string, as defined in RFC 2045 section 6\.7 This method keeps state and breaks the line  every time it is longer than 76 characters\.<br />The state is reset each time [AddPartHeader](AddPartHeader.md) is called\.<br />|


