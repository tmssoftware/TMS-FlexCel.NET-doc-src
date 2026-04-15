---
uid: TProtection.SetSharedWorkbookProtection
description: TProtection.SetSharedWorkbookProtection
---

# TProtection\.SetSharedWorkbookProtection Method

Protects the change history from being removed\. On Excel goto Protect\->Protect Shared Workbook to check it\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetSharedWorkbookProtection(String sharedWorkbookPassword, <a href="../TSharedWorkbookProtectionOptions/index.md">TSharedWorkbookProtectionOptions</a> sharedWorkbookProtectionOptions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sharedWorkbookPassword**|String|Password to protect this setting\. You can set it to null to clear it\.|
||**sharedWorkbookProtectionOptions**|[TSharedWorkbook&#8203;Protection&#8203;Options](../TSharedWorkbookProtectionOptions/index.md)|The options to protect\.|


## See also

* [TProtection](../TProtection/index.md)

