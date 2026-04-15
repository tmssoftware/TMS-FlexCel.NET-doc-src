---
uid: AndroidGuide
---

# FlexCel Android Guide

## Introduction

As it is the case with [iOS](xref:iOSGuide) and most of the platforms we support, the FlexCel code you have to write for Android itself is very similar to the code for normal "Full-Framework" .NET apps in Windows. We’ve reused most of the code from FlexCel in our Android implementation, and you can still use APIMate, the Demos, everything that you could in Windows when coding for Android.

## Fonts

The biggest difference with Windows apps is that Android by default has a single font: “**Roboto**”. When exporting documents to PDF the lack of extra fonts can be a problem.

There are multiple ways to workaround this:

### 1. Replacing all fonts in the document by internal fonts. 

If you are **only using [ANSI Windows-1252 ](https://en.wikipedia.org/wiki/Windows-1252) characters** and a single font, and you don’t care about the exact font used, you can use the code:

[FlexCelPdfExport.FontMapping](~/api/FlexCel.Render/FlexCelPdfExport/FontMapping.md) = [TFontMapping](~/api/FlexCel.Pdf/TFontMapping.md).ReplaceAllFonts;

before exporting to PDF.

A PDF viewer is required to understand 3 basic fonts: A Sans-Serif (Arial or Helvetica like), a Serif (Times or Times New Roman like), and a proportional font (Courier or Courier New like).

So if you don’t embed any font and are fine with using the internal fonts, you can get a smaller file and forget about other issues by replacing the fonts by internal ones**. However, note that this will only work if you are not using characters outside of the [ANSI Windows-1252 range](https://en.wikipedia.org/wiki/Windows-1252)**: The internal fonts don’t support Unicode, so if you have Unicode characters, you need to provide a font that has the needed characters.

### 2. Deploying the fonts with your app.

 You can provide FlexCel the fonts you need in the place where FlexCel expects them. The simplest way to do that is to deploy the font files needed as internal assets in your application.

To do it, in the project manager of Visual Studio, right click in the Assets folder and create a “**fonts**” folder behind it:

<img alt = "visual studio android asset manager" src = "../images/visual-studio-android-asset-manager.png" width = "260" height = "565"/>

> [!Warning]
> 
> **The path is case sensitive**: “Fonts” instead of “fonts” will not work.


> [!Note]
> 
> If you are using .NET Maui, there is no need to setup the Assets. You can copy the fonts directly in Resources/Fonts:
> 
> <img alt = "net maui fonts" src = "../images/net-maui-fonts.png" width = "351" height = "435"/>
> 
> And FlexCel will pick them from there. This way you can use the fonts in both FlexCel and your app.






Also note that all assets should have their “Build action” set to “AndroidAsset”:

<img alt = "visual studio assets build action" src = "../images/visual-studio-assets-build-action.png" width = "404" height = "236"/>


> [!Important]
> 
> Make sure you have the rights to distribute the fonts that you deploy.



### 3. Providing the font data via an event.

If you deploy your fonts to a “fonts” folder inside your app assets as explained in the point above, then you have nothing more to do.

But if your app already deploys the fonts to some other folder, you can use the **[FlexCelPdfExport.GetFontFolder](~/api/FlexCel.Render/FlexCelPdfExport/GetFontFolder.md)** event to change where FlexCel will look for the fonts. For example, if your fonts happen to be inside a folder in your assets named Shared Fonts, you could use the following code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FlexCelPdfExport</span><span style="color:#001080;--shiki-dark:#9CDCFE"> pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FlexCelPdfExport</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">GetFontFolder</span><span style="color:#000000;--shiki-dark:#D4D4D4"> += (</span><span style="color:#001080;--shiki-dark:#9CDCFE">sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">e</span><span style="color:#000000;--shiki-dark:#D4D4D4">) =></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            e</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FontPath</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"@Shared Fonts"</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        };</span></span>
<span class="line"></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        pdf</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Export</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"result.pdf"</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



Take a look at the “@” sign the code above. To use fonts that you included as assets, you need to return a string starting with a “@” sign in the GetFontFolder event.

So for example to specify that the fonts are in the "fonts" folder asset, you would return "@fonts" on the OnGetFontFolder event. (“@fonts” is the default used by FlexCel and covered in point 2 of this document).

> [!Tip]
> 
> Of course you can specify any folder in the Android device, not only assets. If the fonts are not in assets, just specify the full folder without a starting @.


## A note about Encodings

When you create an iOS or Android application, by default it will come with a limited number of encodings.
This is to keep application size small. Those encodings include for example ASCII and Unicode, but no Win1252 (encoding used in
western Windows machines) or IBM 437 (encoding used in zip files).

FlexCel will work in most cases with the reduced number of encodings, but there are some rare cases where we need the full list of encodings. An example is
when reading an Excel 95 file, and there are a couple of other cases more.

So in order to not have problems with non-existing encodings, it might be a good idea to click in your project properties and add "west" encodings.

* In iOS: Go to Build->iOS Build and select the "Advanced" tab. There in the "Internationalization" section choose "west".
* In Android: Go to Build->Android Build and select the "Linker" tab. There in the "Internationalization" section choose "west".

If you are worried about the extra size you can skip this step. FlexCel will still work in most of the cases without the additional encodings.


## Saving files

Android has 2 types of storage: "Internal storage" and "External storage". While historically internal storage might have been in the device and external outside it, today there is normally no such difference. What makes internal different from external is the permissions: Your app has full permissions to the internal storage, and those files belong to your app. If you uninstall the app, the files on its internal storage will be deleted with it. On the other side, you need permissions for external storage, and those files are available for other apps too.

### Internal storage

For internal storage there is not much more to say: You can create, modify and delete those files as you like. 
To get the path to the internal storage from your code, you can use 


[System.Environment.GetFolderPath(System.Environment.SpecialFolder.Personal)](https://docs.microsoft.com/en-us/dotnet/api/system.environment.getfolderpath)


> [!Note]
> 
> The .NET API shown above is cross-platform, so they it can also be used in for example iOS and it will point to similar folders there. On the other hand, there are Android-specific APIs like Application.Context.FilesDir or Android.Content.Context.GetExternalFilesDir(string type) which will only work in Android. 


### External storage

External storage can on its own be divided into 2 different types: **Private** and **Public** external storage. Both are publicly available for the rest of the apps, but conceptually private files are expected to be used by your app, while public files are to be freely shared. 

To save a file in external storage, you can use


  * For private external storage: [Android.Content.Context.GetExternalFilesDir(string type)](https://docs.microsoft.com/en-us/dotnet/api/android.content.context.getexternalfilesdir)

  * For public external storage: [Android.OS.Environment.GetExternalStoragePublicDirectory(string directoryType)](https://learn.microsoft.com/en-us/dotnet/api/android.os.environment.getexternalstoragepublicdirectory)

> [!Note]
> 
> The APIs for external storage are not cross-platform, likely due to the fact that external storage is an Android-only concept. 




You can find a good description of external storage here : https://docs.microsoft.com/en-us/xamarin/android/platform/files/external-storage

Also, you can check https://developer.android.com/training/data-storage/files for more information about the kind of folders where you can save the data.


#### Getting permissions to external storage

In order to read or save a file into external storage, you first need to get permissions from Android. In older Android versions, adding those permissions to the manifest was enough. But if you target Android 6 or newer, you also need to dynamically ask for the permissions when you want to use them.

You can find the code needed to ask for the permissions here:


https://docs.microsoft.com/en-us/xamarin/android/app-fundamentals/permissions



## Sharing files

### A tale of two APIs

A long, long time ago, the way to share files in Android was to store the file in external storage and then call an intent to share the file. This had multiple problems, one of those being that both the app sharing the file and the app consuming it should have permissions to read/write external storage.

To fix this, Android introduced the [FileProvider](https://developer.android.com/reference/android/support/v4/content/FileProvider) class which was made available via a [support library](https://developer.android.com/topic/libraries/support-library/features#v4) to Android 4 (Ice Cream Sandwich) and later.


But there was little reason to change the FileProvider API, since the old API was still working despite its problems. That changed with Android 7 (Nougat), which deprecated the old way to share files: https://developer.android.com/about/versions/nougat/android-7.0-changes#perm

And still, there was no need to change the old ways: you could still target an older Android version and have it run in Android 7 without issues. The new behavior only happened if you explicitly targeted Android 7.

> [!Note]
> 
> The versions in Android can be a little confusing, and it makes sense that we clarify them a little before continuing. 
> 
> The **target** version in Android is **not the minimum Android version your app will run**. The minimum version is given by **minSdkVersion**. The target version instead is the version your app is optimized for. You can target Android 7 and still have a minimum version of Android 4, but if you target Android 7, the Android 7 rules will apply to your code so the old way to share files won't work. If you target Android 4 (and have a minimum version of Android 4 too), then the Android 4 rules will apply, even if you are running in Android 7.
> 
> This all means that if you target Android 4 and have a minimum SDK of Android 4, you don't have to care about the new Android 7 rules, and your app will still work in Android 7. If you target Android 7, even if your minimum supported version is still 4, you have to use the new way to share files.
> 
> You can read more about Android versioning here: https://developer.android.com/guide/topics/manifest/uses-sdk-element#ApiLevels


Now, going back to our story: in August 2018 this all changed again. Google started to [ask for a **target** version of 8.0 or newer](https://android-developers.googleblog.com/2017/12/improving-app-security-and-performance.html) to be able to publish in the Play store. When you set a target version of 8.0 (no matter if your minimum version is lower), then the old-style way to share files won't work anymore in devices running Nougat or later. Old tricks won't work anymore, and it is time to change to the new system.

> [!Important]
> 
> Since Android 9, the [support library](https://developer.android.com/topic/libraries/support-library/features#v4)  is also deprecated, and now FileProvider is at https://developer.android.com/reference/androidx/core/content/FileProvider
> 
> So you need to decide what to use: If the not-deprecated androidx which only supports Android 9 or newer, or the old support library which isn't updated anymore but supports older devices.
> 
> 
> 


In the examples bundled with FlexCel we will show AndroidX, but note the differences with Support Library. 
If you want a working example with Support Library, you can find it in GitHub: 
https://github.com/tmssoftware/TMS-FlexCel.NET-demos/releases/tag/v7.1.2.1


## Converting to AndroidX
To convert your application to AndroidX, you need to install the [AndroidX nuget package](https://www.nuget.org/packages?q=Tags%3A%22AndroidX%22+Authors%3A%22Microsoft%22)

You can find more information here: https://docs.microsoft.com/en-us/xamarin/android/platform/androidx


Once you've done that, you need to adapt the FileProvider from android.support.v4.content.FileProvider to androidx.core.content.FileProvider as shown below.

## Using FileProvider to share files

To share files in the new way, you need to define a [FileProvider](https://developer.android.com/reference/androidx/core/content/FileProvider).

You can read about the concepts here: https://developer.android.com/training/secure-file-sharing/

And in the rest of this section we will discuss how to share a simple file created by FlexCel. You can find a finished working example here: [LangWars](xref:LangWars-CSharp_/_Mobile_/_Android-Native)

### Step 1. Declare the file provider. 

You can do this in two different ways:

  * You can manually edit your properties/AndroidManifest.xml file, and add the following &lt;provider> below the &lt;application> tag:

  <pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">   &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">application</span><span style="color:#000000;--shiki-dark:#D4D4D4"> ...</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
  <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">      ...</span></span>
  <span class="line"><span style="color:#800000;--shiki-dark:#808080">      &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">provider</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> android:name</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"androidx.core.content.FileProvider"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> </span></span>
  <span class="line"><span style="color:#E50000;--shiki-dark:#9CDCFE">         android:grantUriPermissions</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"true"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> </span></span>
  <span class="line"><span style="color:#E50000;--shiki-dark:#9CDCFE">         android:exported</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"false"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> </span></span>
  <span class="line"><span style="color:#E50000;--shiki-dark:#9CDCFE">         android:authorities</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"${applicationId}.fileprovider"</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
  <span class="line"><span style="color:#800000;--shiki-dark:#808080">         &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">meta-data</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> android:name</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"android.support.FILE_PROVIDER_PATHS"</span><span style="color:#000000;--shiki-dark:#D4D4D4"> </span></span>
  <span class="line"><span style="color:#E50000;--shiki-dark:#9CDCFE">            android:resource</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"@xml/file_provider_paths"</span><span style="color:#800000;--shiki-dark:#808080"> /></span></span>
  <span class="line"><span style="color:#800000;--shiki-dark:#808080">      &#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">provider</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
  <span class="line"><span style="color:#800000;--shiki-dark:#808080">   &#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">application</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
  <span class="line"></span></code></pre>
  
    
> [!Note]
> 
> To use support library instead of AndroidX, set the provider to be:
> <pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">&#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">provider</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> android:name</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"android.support.v4.content.FileProvider"</span></span>
> <span class="line"></span></code></pre>
> 
> Also note that it is always "android.support.FILE_PROVIDER_PATHS", even in AndroidX
> 

  
  * If you don't want to manually edit AndroidManifest.xml, you can use the [ContentProviderAttribute](https://developer.xamarin.com/api/type/Android.Content.ContentProviderAttribute/) instead. You need to define a class that inherits from AndroidX.Core.Content.FileProvider and add an attribute like:

  <pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">   [</span><span style="color:#267F99;--shiki-dark:#4EC9B0">ContentProvider</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span></span>
  <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">      new</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] { </span><span style="color:#001080;--shiki-dark:#9CDCFE">FileProviderAuthority</span><span style="color:#000000;--shiki-dark:#D4D4D4"> },</span></span>
  <span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">      Name</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"langwars.custom.FileProvider"</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
  <span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">      GrantUriPermissions</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
  <span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">      Exported</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">false</span></span>
  <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">      ),</span></span>
  <span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    MetaData</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span></span>
  <span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">      name</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#A31515;--shiki-dark:#CE9178">"android.support.FILE_PROVIDER_PATHS"</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
  <span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">      Resource</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"@xml/file_provider_paths"</span></span>
  <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">      )</span></span>
  <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    ]</span></span>
  <span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    public</span><span style="color:#0000FF;--shiki-dark:#569CD6"> class</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> LangWarsCustomFileProvider</span><span style="color:#000000;--shiki-dark:#D4D4D4">: </span><span style="color:#267F99;--shiki-dark:#4EC9B0">AndroidX</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Core</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">Content</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FileProvider</span></span>
  <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
  <span class="line"></span>
  <span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
  <span class="line"></span></code></pre>
  


  Where you would have to replace "FileProviderAuthority" with a constant that uniquely identifies your provider among *all* installed applications. Normally you use "your_app_id.fileprovider" here, and whatever name you use, it is the name you will have to use below in step 4. In method 2.1, we used "${applicationId}.fileprovider" as value for the authority.

  The second approach can be cleaner in that it doesn't require to manually modify the app manifest, but on the other hand it needs to define a new custom provider when you could just use the built-in FileProvider. In our demo, we choose to simply modify the manifest. 

### Step 2. Declare the paths that the FileProvider can use.

In step 1 we defined a resource:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">Resource</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#A31515;--shiki-dark:#CE9178">"@xml/file_provider_paths"</span></span>
<span class="line"></span></code></pre>


Now we need to create this resource, where we will tell Android which are the paths that the provider will use. To do so, we create an "xml" folder under the "Resources" folder, and inside that folder, we create a file named **file_provider_paths.xml**

<img alt = "file provider paths" src = "../images/file-provider-paths.png" width = "254" height = "381"/>

For our example, we are going to store the file in the root data folder in the internal memory, so we will add this to the provider paths. The file **file_provider_paths.xml** will be:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;?</span><span style="color:#800000;--shiki-dark:#569CD6">xml</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> version</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"1.0"</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> encoding</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"utf-8"</span><span style="color:#800000;--shiki-dark:#808080"> ?></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">paths</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">    &#x3C;</span><span style="color:#800000;--shiki-dark:#569CD6">files-path</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> name</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"files"</span><span style="color:#E50000;--shiki-dark:#9CDCFE"> path</span><span style="color:#000000;--shiki-dark:#D4D4D4">=</span><span style="color:#0000FF;--shiki-dark:#CE9178">"."</span><span style="color:#800000;--shiki-dark:#808080"> /></span></span>
<span class="line"><span style="color:#800000;--shiki-dark:#808080">  &#x3C;/</span><span style="color:#800000;--shiki-dark:#569CD6">paths</span><span style="color:#800000;--shiki-dark:#808080">></span></span>
<span class="line"></span></code></pre>

If you need to share a file in external storage or on a different path, you should change this file accordingly. For more information about what you can write in this file, please read https://developer.android.com/reference/androidx/core/content/FileProvider#SpecifyFiles


### Step 3. Write the code.

Once the provider is correctly declared, the last step is to write the code to share the file. The code we used in the example is as follows:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">  Intent</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Sender</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Intent</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ActionSend</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">  Sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetType</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">StandardMimeType</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Xlsx</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">  Java</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">IO</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#267F99;--shiki-dark:#4EC9B0">File</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">filePath</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">  var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> contentUri</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">AndroidX</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Core</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Content</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FileProvider</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetUriForFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">activity</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">activity</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ApplicationContext</span><span style="color:#000000;--shiki-dark:#D4D4D4">!.</span><span style="color:#001080;--shiki-dark:#9CDCFE">PackageName</span><span style="color:#000000;--shiki-dark:#D4D4D4"> + </span><span style="color:#A31515;--shiki-dark:#CE9178">".fileprovider"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xlsFile</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">  Sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">PutExtra</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Intent</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ExtraStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">contentUri</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">  Sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetFlags</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">ActivityFlags</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">GrantReadUriPermission</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">  activity</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">StartActivity</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Intent</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">CreateChooser</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Sender</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"Select application"</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span>
<span class="line"></span></code></pre>


**The authority we used for GetUriForFile (*ApplicationContext.PackageName + ".fileprovider"*) is the same as the authority we defined in step 2.**

> [!Note]
> 
> If you get a Java.Lang.NullPointerException error when trying your app, you most likely didn't define the provider right. Make sure that the name of the provider in the xml definition is the same as the name you use in your code, and that the provider is correctly embedded in the manifest.




