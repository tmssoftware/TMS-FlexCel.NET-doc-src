---
uid: TSheetProtectionOptions.TSheetProtectionOptions
description: TSheetProtectionOptions.TSheetProtectionOptions
---

# TSheetProtectionOptions\.TSheetProtectionOptions Constructor

## Overloads

* [TSheetProtectionOptions\.TSheetProtectionOptions](#tsheetprotectionoptionstsheetprotectionoptions)
* [TSheetProtectionOptions\.TSheetProtectionOptions\(Boolean\)](#tsheetprotectionoptionstsheetprotectionoptionsboolean)
* [TSheetProtectionOptions\.TSheetProtectionOptions\(TProtectionType\)](#tsheetprotectionoptionstsheetprotectionoptionstprotectiontype)

# TSheetProtectionOptions\.TSheetProtectionOptions
Initializes a not protected block\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TSheetProtectionOptions()</code></pre>

## See also

* [TSheetProtectionOptions](../TSheetProtectionOptions/index.md)

# TSheetProtectionOptions\.TSheetProtectionOptions\(Boolean\)
Creates a protected or unprotected sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TSheetProtectionOptions(Boolean allTrue)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**allTrue**|Boolean|If true, all properties on this class will be set to true\.<br />This means cells on the sheet will be protected, and things like Cell formatting will be not\.<br />If false, all properties will be set to false\.|


## See also

* [TSheetProtectionOptions](../TSheetProtectionOptions/index.md)

# TSheetProtectionOptions\.TSheetProtectionOptions\(TProtectionType\)
Creates a protected or unprotected sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TSheetProtectionOptions(<a href="../TProtectionType.md">TProtectionType</a> protectAll)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**protectAll**|[TProtectionType](../TProtectionType.md)|If true, all things in the sheet will be protected\. this means a property like [Contents](Contents.md)  will be true, and others like [CellFormatting](CellFormatting.md)  will be false\.<br />If false, nothing will\.|


## See also

* [TSheetProtectionOptions](../TSheetProtectionOptions/index.md)

