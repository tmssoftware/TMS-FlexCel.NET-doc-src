---
uid: TUnsupportedFormula.TUnsupportedFormula
description: TUnsupportedFormula.TUnsupportedFormula
---

# TUnsupportedFormula\.TUnsupportedFormula Constructor

## Overloads

* [TUnsupportedFormula\.TUnsupportedFormula](#tunsupportedformulatunsupportedformula)
* [TUnsupportedFormula\.TUnsupportedFormula\(TUnsupportedFormulaErrorType, TCellAddress, String, String\)](#tunsupportedformulatunsupportedformulatunsupportedformulaerrortype-tcelladdress-string-string)
* [TUnsupportedFormula\.TUnsupportedFormula\(TUnsupportedFormulaErrorType, TCellAddress, String, String, TCellAddressWithFileName\[\]\)](#tunsupportedformulatunsupportedformulatunsupportedformulaerrortype-tcelladdress-string-string-tcelladdresswithfilename)

# TUnsupportedFormula\.TUnsupportedFormula
Creates a new empty instance\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TUnsupportedFormula()</code></pre>

## See also

* [TUnsupportedFormula](../TUnsupportedFormula/index.md)

# TUnsupportedFormula\.TUnsupportedFormula\(TUnsupportedFormulaErrorType, TCellAddress, String, String\)
Creates a new instance of a TUnsupported formula class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TUnsupportedFormula(<a href="../TUnsupportedFormulaErrorType.md">TUnsupportedFormulaErrorType</a> aErrorType, <a href="../TCellAddress/index.md">TCellAddress</a> aCell, String aFunctionName, String aFileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aErrorType**|[TUnsupported&#8203;Formula&#8203;Error&#8203;Type](../TUnsupportedFormulaErrorType.md)|See [ErrorType](ErrorType.md)|
||**aCell**|[TCellAddress](../TCellAddress/index.md)|See [Cell](Cell.md)|
||**aFunctionName**|String|See [FunctionName](FunctionName.md)|
||**aFileName**|String|See [FileName](FileName.md)|


## See also

* [TUnsupportedFormula](../TUnsupportedFormula/index.md)

# TUnsupportedFormula\.TUnsupportedFormula\(TUnsupportedFormulaErrorType, TCellAddress, String, String, TCellAddressWithFileName\[\]\)
Creates a new instance of a TUnsupported formula class\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TUnsupportedFormula(<a href="../TUnsupportedFormulaErrorType.md">TUnsupportedFormulaErrorType</a> aErrorType, <a href="../TCellAddress/index.md">TCellAddress</a> aCell, String aFunctionName, String aFileName, <a href="../TCellAddressWithFileName/index.md">TCellAddressWithFileName</a>[] aStackTrace)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aErrorType**|[TUnsupported&#8203;Formula&#8203;Error&#8203;Type](../TUnsupportedFormulaErrorType.md)|See [ErrorType](ErrorType.md)|
||**aCell**|[TCellAddress](../TCellAddress/index.md)|See [Cell](Cell.md)|
||**aFunctionName**|String|See [FunctionName](FunctionName.md)|
||**aFileName**|String|See [FileName](FileName.md)|
||**aStackTrace**|[TCellAddress&#8203;With&#8203;File&#8203;Name](../TCellAddressWithFileName/index.md)\[\]|See [StackTrace](StackTrace.md)|


## See also

* [TUnsupportedFormula](../TUnsupportedFormula/index.md)

