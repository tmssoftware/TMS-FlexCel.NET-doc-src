---
uid: GetFontFolderEventArgs.FontPath
description: GetFontFolderEventArgs.FontPath
---

# GetFontFolderEventArgs\.FontPath Property

Return here the font path to the "Fonts" folder where ttf files are located\.

FlexCel will search in the folder you return here, and in \*\*all subfolders\*\* of that folder for ttf files\.


In Android, we use a "@folder" syntax to refer to assets\. So for example to specify that the fonts are in the "fonts" folder asset, return "@fonts" here\. If the fonts are in a normal folder, just return the folder\.



You can return more than one folder here, separating them with semicolons \(;\)\. So you could for example return the string 'c:\\font1folder;c:\\font2folder' and FlexCel will search inside font1folder and font2folder\.



Note: In FlexCel 6 we've changed this name from "FontFolder" to "FontPath" because the behavior changed, so you code won't compile and you get a chance to fix the FontFolder references\.
In FlexCel 5 or older, after specifying the path, FlexCel would append "\.\.\\Fonts" to whatever you specified, unless a variable "AppendFontFolder" was true\. In FlexCel 6 we've simplified this in order to comply with all the possible font folders in different OSs\. Now "FontPath" is the actual font path, FlexCel won't add anything to it\.

**When replacing FontFolder by FontPath in your app, make sure to Add "\.\.\\Fonts" if needed, as FontPath won't add it\.**

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public String FontPath { get; set; }</code></pre>

## See also

* [GetFontFolderEventArgs](../GetFontFolderEventArgs/index.md)

