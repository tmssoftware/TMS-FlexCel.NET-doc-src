---
uid: PdfWriter.GetFontFolder
description: PdfWriter.GetFontFolder
---

# PdfWriter\.GetFontFolder Property

Use this event if you want to provide your own font information for embedding for a particular object instance\.

For changing the font folder for the full application, use [GetFontFolderGlobal](GetFontFolderGlobal.md) instead\.
Normally FlexCel will search for fonts on \[System\]\\Fonts folder and %localappdata%\\Microsoft\\Windows\\Fonts\. If your fonts are in  other location, you can tell FlexCel where they are here\. If you prefer just to give FlexCel the full data on the font, you can use [GetFontData](GetFontData.md) event instead\.



Note that you can return more than one path by separating them with semicolons\. For example if you return "c:\\fonts1;c:\\fonts2" FlexCel will search both in fonts1 and fonts2\. Every folder you specify here must have at least one font\.


FlexCel will search in the folders you return here, and in \*\*all subfolders\*\* of that folders for ttf files\.



In Android, we use a "@folder" syntax to refer to assets\. So for example to specify that the fonts are in the "fonts" folder asset, return "@fonts" here\. If the fonts are in a normal folder, just return the folder\.


## Remarks

FlexCel by default won't try to scan folders if the graphics library used by FlexCel returns the TTF tables directly\. If you are using SKIA or CoreGraphics, this event might not be called\. To ensure this event is called no matter what underlying graphics engine is used, you will need to set [FlexCelConfig.ForcePdfFontsFromDisk](../../FlexCel.Core/FlexCelConfig/ForcePdfFontsFromDisk.md) to true\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public <a href="../GetFontFolderEventHandler.md">GetFontFolderEventHandler</a> GetFontFolder { get; set; }</code></pre>

## Examples

The following code will setup a GetFontFolder event that searches for a font first in c:\\MyFonts, and if the font isn't there, it will search in the default FlexCel search path:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    PdfWriter</span><span style="color:#001080;--shiki-dark:#9CDCFE"> pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> PdfWriter</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">GetFontFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4"> += (</span><span style="color:#001080;--shiki-dark:#9CDCFE">sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">e</span><span style="color:#000000;--shiki-dark:#D4D4D4">) =></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        e</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FontPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"c:</span><span style="color:#EE0000;--shiki-dark:#D7BA7D">\\</span><span style="color:#A31515;--shiki-dark:#CE9178">MyFonts;"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> + </span><span style="color:#001080;--shiki-dark:#9CDCFE">e</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FontPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    };</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // Note: If the font is in c:\MyFonts, you need to tell the Operating System</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // to search in that folder too.</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">TUIFont</span><span style="color:#001080;--shiki-dark:#9CDCFE"> MyFont</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TUIFont</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Create</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"MyFont"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">12</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">TUISolidBrush</span><span style="color:#001080;--shiki-dark:#9CDCFE"> redBrush</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TUISolidBrush</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Create</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Colors</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Red</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">DrawString</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"Hello"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">MyFont</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">redBrush</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">100</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">100</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>



## See also

* [PdfWriter](../PdfWriter/index.md)

