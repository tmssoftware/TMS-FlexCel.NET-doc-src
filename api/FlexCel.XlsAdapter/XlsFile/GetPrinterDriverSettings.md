---
uid: XlsFile.GetPrinterDriverSettings
description: XlsFile.GetPrinterDriverSettings
---

# XlsFile\.GetPrinterDriverSettings Method

Returns printer driver settings\. This method is not intended to be used alone, but together with [ExcelFile.SetPrinterDriverSettings](../../FlexCel.Core/ExcelFile/SetPrinterDriverSettings.md) to copy printer driver information from a file to another\.


## Remarks

Excel stores printer settings in **two places**
1. Standard printer settings: You can set/read this with [ExcelFile.PrintPaperSize](../../FlexCel.Core/ExcelFile/PrintPaperSize.md),  [ExcelFile.PrintScale](../../FlexCel.Core/ExcelFile/PrintScale.md), [ExcelFile.PrintLandscape](../../FlexCel.Core/ExcelFile/PrintLandscape.md), [ExcelFile.PrintXResolution](../../FlexCel.Core/ExcelFile/PrintXResolution.md), [ExcelFile.PrintYResolution](../../FlexCel.Core/ExcelFile/PrintYResolution.md) and [ExcelFile.PrintCopies](../../FlexCel.Core/ExcelFile/PrintCopies.md)
2. Printer driver settings: You can access this with GetPrinterDriverSettings and SetPrinterDriverSettings\.<br />

**NOTE THAT THOSE PLACES STORE DUPLICATED INFORMATION\.**  For example, Excel stores the PageSize on both *Standard printer settings* and *Printer driver settings\.*



Always that a value is stored on both places, *\(1\) Standard printer settings* takes preference\.




If you set PaperSize = A4 on standard settings and PaperSize = A5 on driver settings, A4 will be used\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TPrinterDriverSettings/index.md">TPrinterDriverSettings</a> GetPrinterDriverSettings()</code></pre>

## Examples

To copy the printer driver information from an empty template to the working file, use:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xlsWorkingCopy</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetPrinterDriverSettings</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xlsTemplate</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetPrinterDriverSettings</span><span style="color:#000000;--shiki-dark:#D4D4D4">());</span></span>
<span class="line"></span></code></pre>

If you have defined a printer specific paper size, and you want to use it, you should call

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xlsWorkingCopy</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">PrintPaperSize</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xlsTemplate</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">PrintPaperSize</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span></code></pre>

after copying the driver settings\.


## See also

* [XlsFile](../XlsFile/index.md)

