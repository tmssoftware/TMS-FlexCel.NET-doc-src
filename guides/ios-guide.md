---
uid: iOSGuide
---

# FlexCel iOS Guide

## Introduction

The FlexCel code you have to write for iOS itself is very similar to normal FlexCel for Windows code.

This is for example the code needed to create a file in Windows:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> CreateFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"FlexCel says hello!"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Save</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"result.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>


And this is the code needed to create the same file in iOS:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    static</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> CreateFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"FlexCel says hello!"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Save</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"result.xlsx"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>




There are really not many differences, and this applies to most FlexCel code you can write: It is exactly the same. So why are we covering iOS in a separate document? What else can we say that is not covered in the other documents?

Well, while most FlexCel code will be the same, there is a fundamental difference between iOS and Windows: **Files in iOS are in a sandbox**. You can’t just open a file in “My Documents” and save it in another place in the disk. Actually, you can’t access *any* file outside the folder where your application is installed. How to deal with the file sandbox is what we are going to cover on the rest of this file.

## The document Sandbox

When working in Windows, applications can access almost any file in the hard drive. Which is a nice thing from a usability point of view, but a complete nightmare from a security point of view. Imagine you download an application from  the internet, how do you prevent it from encrypting all the documents in your hard drive and then asking for some ransom money in order to decrypt them again?

For this reason, in iOS your application can only read and write to the folder where it is installed or its subfolders. This gives you the added advantage that when you uninstall the app it is gone completely, as it can’t leave garbage all over your hard disk. But on the other side, how do you work with a restriction like this? How do you create a file in Excel, open it with FlexCel, modify its values and give it back to Excel, if FlexCel and Excel can’t see each other at all?

The first way to share things is for special files: Apps can access certain other files such as address book data and photos, but only through APIs specifically designed for that purpose. But this isn’t a general solution, and while it might work for images, it won’t work for xls/x or PDF files.

The solution for more general files comes in 2 parts:

1. In order to do anything useful with the xls/x, pdf, or html files FlexCel can generate, you need to **Export** them to other apps.

2. To be able to read files from other apps like Dropbox or the email, you need to **Import** the files from the other apps.

With this Import/Export system, your application can’t open any file that wasn’t given to it. In order to open a file, the user needs to export it to your app.

### A look at some of the available folders for your application

Before we continue, and having established that you can’t write to any folder in the device, let’s look at the folders where you can read or write:

-   **&lt;Application\_Home&gt;/Documents/** This is where you normally will put your files. Backed up by iTunes.

-   **&lt;Application\_Home&gt;/Documents/Inbox** This is where other apps will put the files they want to share when exporting to your app. **Read only**. Backed up by iTunes.

-   **&lt;Application\_Home&gt;/Library/** This is for the files that ship with your app, but not for user files. You could for example put xls/x templates here.

-   **&lt;Application\_Home&gt;/tmp/** The files you write here might be deleted when your app is not running. Not backed up by iTunes.

Those are at a glance the most important folders you need to know about. You can get a more complete description of the available folders in the [Apple documentation]( https://developer.apple.com/library/content/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html#//apple_ref/doc/uid/TP40010672-CH2-SW4).

### Importing files from other apps

#### Registering your app with iOS

In order to be able to interact with files from other applications, you need to register your application as a program that can handle the required file extensions. To do so, you need to modify the file Info.plist in your app bundle.

For handling xls or xlsx files, you would need to add the following to your Info.plist:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">CFBundleDocumentTypes</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">		&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">CFBundleTypeName</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">Excel document</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">CFBundleTypeRole</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">Editor</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">LSHandlerRank</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">Owner</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">LSItemContentTypes</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">com.microsoft.excel.xls</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">org.openxmlformats.spreadsheetml.sheet</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">com.tms.flexcel.xlsx</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">com.tms.flexcel.xlsm</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">		&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">LSSupportsOpeningDocumentsInPlace</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">true</span><span style="color:#800000;--shiki-dark:#808080">/></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UIFileSharingEnabled</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">true</span><span style="color:#800000;--shiki-dark:#808080">/></span></span>
<span class="line"></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTExportedTypeDeclarations</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">		&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeDescription</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">Excel xlsx document</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeTagSpecification</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">public.filename-extension</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">xlsx</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">public.mime-type</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">application/vnd.openxmlformats-officedocument.spreadsheetml.sheet</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeConformsTo</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">public.data</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeIdentifier</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">com.tms.flexcel.xlsx</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">		&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">		&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeDescription</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">Excel xlsm document</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeTagSpecification</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">public.filename-extension</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">xlsm</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">public.mime-type</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">application/vnd.ms-excel.sheet.macroEnabled.12</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeConformsTo</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">				&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">public.data</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UTTypeIdentifier</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">			&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">com.tms.flexcel.xlsm</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">		&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">dict</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">array</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"></span>
<span class="line"></span>
<span class="line"></span></code></pre>



You can either do this manually by entering the xml in a code editor (info.plist is just an xml file), or add this from Visual Studio, by clicking in info.plist:

<img alt = "visual studio info plist" src = "../images/visual-studio-info-plist.png" width = "789" height = "469"/>


You can find step-by-step information on how to register your app in the [iOS tutorial](xref:FlexViewTutorial).

When you configure everything, your app will appear in the “Open in” dialog from other applications on your phone:

<img alt = "share sheet" src = "../images/share-sheet.png" width = "393" height = "387"/>

#### Answering to an “Open in” event

Once you’ve registered your application as an app that can handle xls/x files, it will appear in the other application’s “Open in” dialogs. When the user clicks in your app icon, iOS will copy the file to &lt;Your app folder&gt;/Documents/Inbox (See “[A look at some of the available folders for your application](#a-look-at-some-of-the-available-folders-for-your-application)” above).

After that iOS will start your app, and send it an application:OpenUrl: message so you can actually open the file. So in order to do something useful, you will need to listen to application:OpenUrl: event.

Luckily this is straightforward; just open the file AppDelegate.cs in your project and add the following lines:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> override</span><span style="color:#0000FF;--shiki-dark:#569CD6"> bool</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> OpenUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIApplication</span><span style="color:#001080;--shiki-dark:#9CDCFE"> application</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">NSUrl</span><span style="color:#001080;--shiki-dark:#9CDCFE"> url</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> sourceApplication</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">NSObject</span><span style="color:#001080;--shiki-dark:#9CDCFE"> annotation</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">     DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">url</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>




> [!Note]
> 
> OpenURL would get the URL of the file (something like “file://localhost/folder...”) instead of a filename. The [FlexView](xref:FlexView-CSharp_/_Mobile_/_iOS-Native) example shows how to convert the URL into a path, and how to handle an OpenUrl event.


### Exporting files to other apps

Exporting files to other apps is the reverse of what we’ve seen in the previous section: Now we want to show a dialog where we show the user all the applications that can open the file we generated.


You can export a file with the following code:
<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">partial</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> ShareClick</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">MonoTouch</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIKit</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIBarButtonItem</span><span style="color:#001080;--shiki-dark:#9CDCFE"> sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#AF00DB;--shiki-dark:#C586C0">return</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    UIDocumentInteractionController</span><span style="color:#001080;--shiki-dark:#9CDCFE"> docController</span><span style="color:#000000;--shiki-dark:#D4D4D4"> =</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">		new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> UIDocumentInteractionController</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    docController</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Url</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">NSUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">FromFilename</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    docController</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">PresentOptionsMenu</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ShareButton</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


## Printing from iOS

To print an xls or xlsx file created by FlexCel, you need to export it to PDF first (using [FlexCelPdfExport](~/api/FlexCel.Render/FlexCelPdfExport/index.md)). Once the file is in pdf format and saved in your hard drive, just export it to the user as in the sample above.

And the “Print” button will appear among the other options inside the share sheet.

## Backing up files

A note about the files you use with FlexCel. Not all of them might need to be backed up, and Apple considers it **a reason for App Store rejection** if your application is backing up static files (as this will increase backup times and sizes for all users).

If you are using xls or xlsx files as templates for your app, but they aren’t actual data and shouldn’t be backed up, you should use the NSURLIsExcludedFromBackupKey or kCFURLIsExcludedFromBackupKey properties to exclude them from backup.

You can find more information about this topic at: <https://developer.apple.com/library/ios/#qa/qa1719/_index.html>

## Other ways to share files

Besides exporting and importing files, there are two other ways in how you can get files from and to your application:

### iTunes file sharing

Your application can offer “Share in iTunes” functionality. To allow it, you need to add the key:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UIFileSharingEnabled</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">true</span><span style="color:#800000;--shiki-dark:#808080">/></span></span>
<span class="line"></span></code></pre>


To your Info.plist file. Once you add this entry, your app will appear in iTunes and the user will be able to read and write documents from the “Documents” folder of it. The interface is kind of primitive, but it gets the work done.


> [!Warning]
> 
> If you decide to enable iTunes sharing for your app, make sure that the documents in the “Documents” folder are actual documents the user cares about, and put the others somewhere else, like in “Library”. Failing to do so can result in a rejection from the App store. (as you can see here: <http://stackoverflow.com/questions/10767517/rejected-by-uifilesharingenabled-key-set-to-true> )



### Copying files on startup

The last way to put files in your app is to copy them from your app bundle to the “Documents” folder when your app starts

Note that you can only put files **inside** your app bundle, you can’t put a file directly in the “Documents” folder. Because you will not be uploading the Documents folder to the app store; you will upload only the app bundle.

If your application is called “MyApp” and the folders look something like this:

<img alt = "ios document model" src = "../images/ios-document-model.svg" width = "832" height = "512"/>

Then you can only put files in the green folders in the diagram. This is because “MyApp.app” is what will be distributed to the App store, and what your users will download when they download your app.

So, how do we put a file on the blue folders in our distribution package? The usual technique is iOS is to copy them to some folder inside MyApp.app, and on startup of your application, copy those files to “/Documents” or “/Library”


## A note about Encodings
When you create an iOS or Android application, by default it will come with a limited number of encodings.
This is to keep application size small. Those encodings include for example ASCII and Unicode, but no Win1252 (encoding used in
western Windows machines) or IBM 437 (encoding used in zip files).

FlexCel will work in most cases with the reduced number of encodings, but there are some rare cases where we need the full list of encodings. An example is
when reading an Excel 95 file, and there are a couple of other cases more.

So in order to not have problems with non-existing encodings, it might be a good idea to click in your project properties and add "west" encodings.

* In iOS: Go to Build->iOS Build and select the "Advanced" tab. There in the "Internationalization" section choose "west".
* In Android: Go to Build->Android Build and select the "Linker" tab. There in the "Internationalization" section choose "west".

If you are worried about the extra size you can skip this step. FlexCel will still work in most of the cases without the extra encodings.

