---
uid: FlexViewTutorial
---

# iOS Tutorial
## Overview
In this tutorial we will create a small xls/x document viewer. The app isn't particularly useful or flashy, but it is designed to show most concepts you need to know in order to work with files in iOS

> [!Note]
> 
> **The complete source for this tutorial is available as the demo [FlexView](xref:FlexView-CSharp_/_Mobile_/_iOS-Native) in the FlexCel distribution.**


## Step 1. Setting up the Application

Lets start by creating a new iOS app:

<img alt = "new ios app menu" src = "../images/new-ios-app-menu.png" width = "589" height = "156"/>

In the dialog that appears:
<img alt = "new ios app dialog" src = "../images/new-ios-app-dialog.png" width = "890" height = "575"/>

* Type **ios** in the search box (1)
* Select **iOS Application** (2)
* Press **Next** (3)

In the next screen, we will name our app: 
<img alt = "new ios app dialog 2" src = "../images/new-ios-app-dialog-2.png" width = "890" height = "575"/>

  * In this tutorial we will use **FlexView** (1)
  * Select a folder where to save it (2), and press **Next** (3)

And finally, in the last screen:
<img alt = "new ios app dialog 2" src = "../images/new-ios-app-dialog-2.png" width = "890" height = "575"/>
  * Select an ID for the app (1) and make it universal (2)


Then you can go to the application properties, and set icons and the application name.

You might now try running the application, it should show as an empty form in the simulator or the device.

## Step 2. Creating the User Interface


We want to display an Excel file into our application. For this, we will convert the file to pdf using FlexCel, and show the pdf output in a web browser. As this is a native iOS application, not a MAUI one, editing the UI means editing storyboards, which you have to do in XCode.

> [!Note]
> 
> It used to be the case that you could edit the storyboards directly in Visual Studio, but that is not the case anymore. At the time of this writing, you need to edit them in a mac with XCode, and use [this xcsync tool](https://learn.microsoft.com/en-us/dotnet/maui/macios/xcsync) to sync the changes back and forth.
> 
> Other options include using Jetbrain's Rider on the mac, or Visual Studio Code with an extension for editing storyboards. Or not to use storyboards at all and do it all by code.


In this tutorial we are going to use xcsync. So in case you don't have it, the first step is to install it, in the mac:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">dotnet</span><span style="color:#A31515;--shiki-dark:#CE9178"> tool</span><span style="color:#A31515;--shiki-dark:#CE9178"> install</span><span style="color:#0000FF;--shiki-dark:#569CD6"> --global</span><span style="color:#A31515;--shiki-dark:#CE9178"> dotnet-xcsync</span><span style="color:#0000FF;--shiki-dark:#569CD6"> --prerelease</span></span>
<span class="line"></span></code></pre>

You can find a more complete guide here: https://github.com/dotnet/xcsync/blob/main/docs/using-latest-daily.md
Now, let's copy the project to the mac, and type

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">xcsync</span><span style="color:#A31515;--shiki-dark:#CE9178"> generate</span><span style="color:#0000FF;--shiki-dark:#569CD6"> -f</span></span>
<span class="line"></span></code></pre>


This will generate the file `FlexView/obj/xcode/FlexView.xcodeproj`. Double click it to open it in XCode.
Go to `File->New->File from Template` And create a new Storyboard. We will call it "Main.storyboard"
In the designer, drop a WebKit View and a Toolbar. Adjust the anchors so the WebKitView resizes with the window.

<img alt = "ios tutorial storyboard" src = "../images/ios-tutorial-storyboard.png" width = "1469" height = "1159"/>

Name the WebView "**Viewer**".

Create an Outlet for the WebView also named “Viewer” by ctrl-dragging the WebView to the assistant view.

Now save the project and run 
<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">xcsync</span><span style="color:#A31515;--shiki-dark:#CE9178"> sync</span></span>
<span class="line"></span></code></pre>

To import the storyboard back in your project. You should have a new "Main.Storyboard" file.
We need to hook it to the app, and remove the code that prints a "Hello iOS" message. For that, we will add the lines:
<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">UIMainStoryboardFile</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">key</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">Main</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"></span></code></pre>

in Info.plist, after the line:
<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">	&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span><span style="color:#000000;--shiki-dark:#D4D4D4">LaunchScreen</span><span style="color:#800000;--shiki-dark:#808080">&#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">string</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"></span></code></pre>

Also, remove the code in the method `public void WillConnect` as it is not needed anymore. We will use storyboards instead.

Finally, we need to connect the outlet we created with a .NET class. So we should create a new file, `WebViewer.cs` and write the following inside: `

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> ObjCRuntime</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> WebKit</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">namespace</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexView</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    [</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Register</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"WebViewer"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)]</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> partial</span><span style="color:#0000FF;--shiki-dark:#569CD6"> class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> WebViewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">NativeHandle</span><span style="color:#001080;--shiki-dark:#9CDCFE"> handle</span><span style="color:#000000;--shiki-dark:#D4D4D4">) : </span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIViewController</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">handle</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        [</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Outlet</span><span style="color:#000000;--shiki-dark:#D4D4D4">]</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> WKWebView</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4"> { </span><span style="color:#0000FF;--shiki-dark:#569CD6">get</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#0000FF;--shiki-dark:#569CD6">set</span><span style="color:#000000;--shiki-dark:#D4D4D4">; } = </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">!;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> override</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> ViewDidLoad</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            base</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ViewDidLoad</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>


> [!Note]
> 
> In this tutorial we went through the manual and painful way, because the idea is to teach you how it is done. When you have to do it, asking an AI agent to add the components and set everything will likely be simpler. With luck, in future editions, the process will also get simpler. The current process is convoluted, but no matter how you get to this point, the parts that concern FlexCel start below.



## Step 3. Registering the application
The next step is to tell iOS that our application can handle xls and xlsx files. This way, when another app like for example mail wants to share an xls or xlsx file, our application will show in the list of available options:

<img alt = "share sheet" src = "../images/share-sheet.png" width = "393" height = "387"/>

To register our app, we need to change the file Info.plist.

This can be done directly from XCode, but for this example we’ll just open the new generated Info.plist with a text editor, and paste the following text **before** the last &lt;/dict> entry:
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
<span class="line"></span></code></pre>


Once you have done this, if you run the application and have for example an email with an xls or xlsx file, you should see “FlexView” in the list of possible applications where to send the file when you press "Share". You should also be able to the "Files" application in iOS, and either share or "Open With" FlexCelView.

## Step 4. Reading the file sent by another application
If you tried the application after the last step, and pressed the “Open in FlexView” button, you will notice that FlexView starts, but the previewer is still empty. It won’t show the file that the other application sent.

What happens when you press the “Open in FlexView” button is that iOS  will copy the file in the “Documents/Inbox” private folder of FlexView, and send an OpenURL event to our app. We need to handle this event, and use it to load the file in the preview.


Open AppDelegate.cs in Visual Studio, and write the following code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> override</span><span style="color:#0000FF;--shiki-dark:#569CD6"> bool</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> OpenUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIApplication</span><span style="color:#001080;--shiki-dark:#9CDCFE"> application</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">NSUrl</span><span style="color:#001080;--shiki-dark:#9CDCFE"> url</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    string</span><span style="color:#001080;--shiki-dark:#9CDCFE"> sourceApplication</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">NSObject</span><span style="color:#001080;--shiki-dark:#9CDCFE"> annotation</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">      return</span><span style="color:#001080;--shiki-dark:#9CDCFE"> FlexViewViewController</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">url</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>

> [!Tip]
> 
> You might just write “override” inside the AppDelegate class, and Visual Studio will show you a list of possible methods to override.



> [!Note]
> 
> In iOS, we are going to get the URL of the file, not the filename. For example, the URL could be:
> 
> 'file://localhost/private/var/mobile/Applications/9D16227A-CB01-465D-B8F4-AC43D70C8461/Documents/Inbox/test.xlsx'
> 
> And the actual filename would be: ‘/private/var/mobile/Applications/9D16227A-CB01-465D-B8F4-AC43D70C8461/Documents/Inbox/test.xlsx’


But while iOS methods can normally use an URL or a path, C# FileStream expects a path. This is why we need to convert the URL to a path, using the url.Path.

So now it is the time to do the actual work. We need to write the **Open(url)** method, that will convert the file to pdf and display it on the browser. 

> [!Note]
> 
> For this to work, you also need to add a nuget reference to **TMS.FlexCel**



For this, open the file `WebViewer.cs`, and write the following uses at the start:
<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Render</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">using</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCel</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">XlsAdapter</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span></code></pre>

And then type the following code inside the class:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        NSUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">? </span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        string</span><span style="color:#000000;--shiki-dark:#D4D4D4">? </span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> bool</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">NSUrl</span><span style="color:#001080;--shiki-dark:#9CDCFE"> url</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">url</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            return</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Refresh</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        private</span><span style="color:#0000FF;--shiki-dark:#569CD6"> bool</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> Refresh</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            try</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#AF00DB;--shiki-dark:#C586C0">throw</span><span style="color:#0000FF;--shiki-dark:#569CD6"> new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Exception</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"No url provided"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">                XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFolderPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SpecialFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">InternetCache</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ChangeExtension</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#A31515;--shiki-dark:#CE9178">".pdf"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)!);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">FlexCelPdfExport</span><span style="color:#001080;--shiki-dark:#9CDCFE"> pdf</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                             = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCelPdfExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                    using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FileStream</span><span style="color:#001080;--shiki-dark:#9CDCFE"> fs</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FileStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                           FileMode</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Create</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                        pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Export</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">fs</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                    }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                }</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">LoadRequest</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                    NSUrlRequest(NSUrl.FromFilename(PdfPath)));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            catch</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">Exception</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ex</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                Viewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">LoadHtmlString</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"&#x3C;html>Error opening "</span><span style="color:#000000;--shiki-dark:#D4D4D4"> +</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                    System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Security</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SecurityElement</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Escape</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                        Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFileName</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">?.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                    + </span><span style="color:#A31515;--shiki-dark:#CE9178">"&#x3C;br>&#x3C;br>"</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                    + </span><span style="color:#001080;--shiki-dark:#9CDCFE">System</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Security</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SecurityElement</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Escape</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                       ex</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Message</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                    + </span><span style="color:#A31515;--shiki-dark:#CE9178">"&#x3C;/html>"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> NSUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">""</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                return</span><span style="color:#0000FF;--shiki-dark:#569CD6"> false</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            return</span><span style="color:#0000FF;--shiki-dark:#569CD6"> true</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>


Finally, what is left is to call this method when a url is shared with us. For that, you need to change the WillConnect, DidBecomeActive and OpenUrlContexts methods in SceneDelegate.cs:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">       public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> WillConnect</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIScene</span><span style="color:#001080;--shiki-dark:#9CDCFE"> scene</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">UISceneSession</span><span style="color:#001080;--shiki-dark:#9CDCFE"> session</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">UISceneConnectionOptions</span><span style="color:#001080;--shiki-dark:#9CDCFE"> connectionOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            // The storyboard is configured in Info.plist (UISceneStoryboardFile),</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            // so the system automatically creates the window and sets the root view controller</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            // from Main.storyboard's initial view controller.</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            // Handle URL if the app was launched by opening a file</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> urlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">connectionOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UrlContexts</span><span style="color:#000000;--shiki-dark:#D4D4D4">?.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AnyObject</span><span style="color:#0000FF;--shiki-dark:#569CD6"> as</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> UIOpenUrlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">urlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4"> != </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                pendingUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">urlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Url</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">        NSUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">? </span><span style="color:#001080;--shiki-dark:#9CDCFE">pendingUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        [</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Export</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"sceneDidBecomeActive:"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)]</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> DidBecomeActive</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIScene</span><span style="color:#001080;--shiki-dark:#9CDCFE"> scene</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            // Process any pending URL once the view is fully loaded</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">pendingUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> != </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x26;&#x26; </span><span style="color:#001080;--shiki-dark:#9CDCFE">Window</span><span style="color:#000000;--shiki-dark:#D4D4D4">?.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RootViewController</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> WebViewer</span><span style="color:#001080;--shiki-dark:#9CDCFE"> webViewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                webViewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">pendingUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                pendingUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        [</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Export</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"scene:openURLContexts:"</span><span style="color:#000000;--shiki-dark:#D4D4D4">)]</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> OpenUrlContexts</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIScene</span><span style="color:#001080;--shiki-dark:#9CDCFE"> scene</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">NSSet</span><span style="color:#000000;--shiki-dark:#D4D4D4">&#x3C;</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIOpenUrlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">> </span><span style="color:#001080;--shiki-dark:#9CDCFE">urlContexts</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">            // Called when a file is opened while the app is already running</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> urlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">urlContexts</span><span style="color:#000000;--shiki-dark:#D4D4D4">?.</span><span style="color:#001080;--shiki-dark:#9CDCFE">AnyObject</span><span style="color:#0000FF;--shiki-dark:#569CD6"> as</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> UIOpenUrlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">urlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4"> != </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x26;&#x26; </span><span style="color:#001080;--shiki-dark:#9CDCFE">Window</span><span style="color:#000000;--shiki-dark:#D4D4D4">?.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RootViewController</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> WebViewer</span><span style="color:#001080;--shiki-dark:#9CDCFE"> webViewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                webViewer</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Open</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">urlContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Url</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span></code></pre>


If you run the application now and press “Open in FlexView” from another application, FlexView should start and display the file.
You should be able to scroll and pinch to zoom.

### Notes on temporary files and memory usage
Normally when coding for a PC, you want to avoid temporary files. In the code above, we could have directly exported the xls file to a memory stream, and then use that memory stream to create an NSData object and load it directly to the web browser.

But when coding for a phone, things are different. In this case, the memory of the device is limited, and the flash storage is fast and huge (it has to be able to store music and videos).

So, if memory is our constraint, it makes more sense to create a temporary file and read from there. While FlexCel will keep the spreadsheet in memory when opening, it won’t keep the pdf file, which is generated on the fly. So saving this pdf file to a temp place can reduce the memory usage a lot.

Another thing to notice is that we should not write this temporary file to the /Documents folder, because this isn’t user data, and it shouldn’t be backed up by iOS. That’s why we write it to Library/Caches

And the last thing we are missing here, is to remove the file once the WebView loaded it. While this isn’t strictly necessary (iOS will remove files in this cache when it needs space), it is a good practice.

We could remove the file in the Viewer.LoadFinished event, but since we plan to share the file with other apps in the next steps, we will keep it longer. So we will delete the old file before writing a new one.

In `WebViewer.cs`, add the following method:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">       private</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> RemoveOldPdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">()</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> != </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                try</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                    File</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Delete</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                }</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                catch</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                {</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">                    //do nothing, this was just a</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">                    //cache that will get deleted anyway.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                }</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">            }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"></span></code></pre>

And call RemoveOldPdf() as the **first line** in the Refresh() method we wrote above. Note that we could have also saved always to the same filename, so we wouldn’t need to worry about deleting files at all. But when sharing the file, the filename would be lost.

> [!Note]
> 
> While we won’t cover this here, another advantage of using a temporary file is that if your app gets killed by the OS, you can restore the state from the temporary file when restarted.
> 



## Step 5. Modifying the file
For this step, we will be replacing all numbers in the file with random numbers and recalculating the file. While this doesn’t make a lot of sense, it shows how you can modify a file.

In this particular case, the only difficulty is that we can’t overwrite the original file at Documents/Inbox. It is read-only. So we will save it to the Caches folder as tmpFlexCel.xls or tmpFlexCel.xlsx depending on the file format.

Saving it with the same name allows us to not care about deleting the temporary file because it will always be the same. But on the other hand, we need to store the original name of the file so the generated pdf file has the right filename.

So we’ll introduce a new variable:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">string</span><span style="color:#000000;--shiki-dark:#D4D4D4">? </span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span></code></pre>


We will set it to `XlsUrl.Path` in the `Open` method, and we’ll replace the old **XlsUrl.Path** for **XlsPath** in all places where it isn’t dealing with the pdf file.

Finally, we’ll add a button and write this on the event handler:
> [!Note]
> 
> To avoid complexity in this tutorial, we won't cover how to add a button and its event, but you might need to go back to XCode and add them. But you can also ask an agentic AI to do it for you, and it works well.


<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> RandomizeTapped</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">NSObject</span><span style="color:#001080;--shiki-dark:#9CDCFE"> sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4"> || </span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#AF00DB;--shiki-dark:#C586C0">return</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    XlsFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> XlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    //We'll go through all the numeric cells and make them random</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    Random</span><span style="color:#001080;--shiki-dark:#9CDCFE"> rnd</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> Random</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">             colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C; </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">             colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">            object</span><span style="color:#001080;--shiki-dark:#9CDCFE"> val</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValueIndexed</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">ref</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">            if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">val</span><span style="color:#0000FF;--shiki-dark:#569CD6"> is</span><span style="color:#0000FF;--shiki-dark:#569CD6"> double</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellValue</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">			          xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#001080;--shiki-dark:#9CDCFE">rnd</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Next</span><span style="color:#000000;--shiki-dark:#D4D4D4">());</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    //We can't save to the original file, we don't have permissions.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    XlsPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Combine</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFolderPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">		Environment</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">SpecialFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">InternetCache</span><span style="color:#000000;--shiki-dark:#D4D4D4">),</span></span>
<span class="line"><span style="color:#A31515;--shiki-dark:#CE9178">        "tmpFlexCel"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> + </span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetExtension</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Path</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Save</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">XlsPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">    Refresh</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>

This code should do the replacement.


## Step 6. Sending the file to other applications
In [step 4](#step-4-reading-the-file-sent-by-another-application)
we saw how to import a file from another application. In this step we are going to see how to do the opposite: How to export the file and make it available to other applications that handle xls or xlsx files. We will also see how to print the file.

Luckily, this isn’t complex to do.

Go to the UI designer, locate the “item” button in the toolbar, rename it “Share”, and add the following code in the button event handler:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">partial</span><span style="color:#0000FF;--shiki-dark:#569CD6"> void</span><span style="color:#795E26;--shiki-dark:#DCDCAA"> ShareClick</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">MonoTouch</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIKit</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIBarButtonItem</span><span style="color:#001080;--shiki-dark:#9CDCFE"> sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">{</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">          if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#AF00DB;--shiki-dark:#C586C0">return</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">          UIDocumentInteractionController</span><span style="color:#001080;--shiki-dark:#9CDCFE"> docController</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#000000;--shiki-dark:#D4D4D4">();</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">          docController</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Url</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">NSUrl</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">FromFilename</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">PdfPath</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">          docController</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">PresentOpenInMenu</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIBarButtonItem</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span><span style="color:#001080;--shiki-dark:#9CDCFE">sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">}</span></span>
<span class="line"></span></code></pre>


This should show a dialog in your app to share the file with other apps.
And it might be what we want in many cases. But this dialog doesn’t include the options to “Print”, or “Mail”, which might be interesting to show too.

To show the extended options, change the last line in the code above from PresentOpenInMenu to PresentOptionsMenu:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">docController</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">PresentOptionsMenu</span><span style="color:#000000;--shiki-dark:#D4D4D4">((</span><span style="color:#267F99;--shiki-dark:#4EC9B0">UIBarButtonItem</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span><span style="color:#001080;--shiki-dark:#9CDCFE">sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>



> [!Note]
> 
> **Exporting to pdf will show a “Print” option when sharing the file**, allowing us to print it.


## Step 7. Final touches
In this small tutorial we’ve gone from zero to a fully working Excel preview / pdf converter application. But for simplicity, we’ve conveniently “forgotten” about an interesting fact: Excel files can have more than one sheet.

Modifying the app so it allows you to change sheets isn’t complex, on the FlexCel side you just need to use [ExcelFile.SheetCount](~/api/FlexCel.Core/ExcelFile/SheetCount.md) and [ExcelFile.GetSheetName](~/api/FlexCel.Core/ExcelFile/GetSheetName.md)(sheetIndex) to get an array of the sheets, then use [ExcelFile.ActiveSheetByName](~/api/FlexCel.Core/ExcelFile/ActiveSheetByName.md) to set the sheet you want to display.

But while not complex, there is a lot of plumbing needed for that: we need to define a new view in the storyboard, we need to populate a table view with the items, and select the correct one when the user selects a new sheet. Sadly this is a lot of code, and would mean making this tutorial twice as big with little FlexCel code and a lot of UI code that you can get tutorials everywhere, and so we won’t be showing how to do it here. It would make the tutorial much more complex and add very little to it.

