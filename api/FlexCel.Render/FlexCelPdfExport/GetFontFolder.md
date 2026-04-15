---
uid: FlexCelPdfExport.GetFontFolder
description: FlexCelPdfExport.GetFontFolder
---

# FlexCelPdfExport\.GetFontFolder Event

Use this event if you want to provide your own font information for embedding\.
Normally FlexCel will search for fonts on \[System\]\\Fonts folder and %localappdata%\\Microsoft\\Windows\\Fonts\. If your fonts are in  other location, you can tell FlexCel where they are here\. If you prefer just to give FlexCel the full data on the font, you can use [GetFontData](GetFontData.md) event instead\.



Note that this property applies only to this object\. To change the property for the full application, use [PdfWriter.GetFontFolderGlobal](../../FlexCel.Pdf/PdfWriter/GetFontFolderGlobal.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public <a href="../../FlexCel.Pdf/GetFontFolderEventHandler.md">GetFontFolderEventHandler</a> GetFontFolder</code></pre>

## Examples

The following code will setup a GetFontFolder event that searches for a font first in c:\\MyFonts, and if the font isn't there, it will search in the default FlexCel search path:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelPdfExport</span><span style="color:#001080;--shiki-dark:#9CDCFE"> pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCelPdfExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">GetFontFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4"> += (</span><span style="color:#001080;--shiki-dark:#9CDCFE">sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">e</span><span style="color:#000000;--shiki-dark:#D4D4D4">) =></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            e</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FontPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"c:</span><span style="color:#EE0000;--shiki-dark:#D7BA7D">\\</span><span style="color:#A31515;--shiki-dark:#CE9178">MyFonts;"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> + </span><span style="color:#001080;--shiki-dark:#9CDCFE">e</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FontPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        };</span></span>
<span class="line"></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Export</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"result.pdf"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

