---
uid: THSLColor.ToColor
description: THSLColor.ToColor
---

# THSLColor\.ToColor Method

Returns a system color from this instance\. This method is only needed in Visual Basic, in C\# you can just assign the HslColor to the Color:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    TUIColor</span><span style="color:#001080;--shiki-dark:#9CDCFE"> myColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">hslColor</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span></code></pre>

Is the same as:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    TUIColor</span><span style="color:#001080;--shiki-dark:#9CDCFE"> myColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">hslColor</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ToColor</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"></span></code></pre>



## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIColor/index.md">TUIColor</a> ToColor()</code></pre>

## See also

* [THSLColor](../THSLColor/index.md)

