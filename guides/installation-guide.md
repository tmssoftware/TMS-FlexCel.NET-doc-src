---
uid: InstallationGuide
---

# FlexCel Installation Guide
## Choosing how to install FlexCel

You can install FlexCel in 2 different ways:

1. If installing in Windows, you can just run the setup.exe downloaded from our website. It will install all the examples, the dlls, the NuGet packages and the docs.
2. If installing in other platforms like macOS or Linux, we don't have an automatic setup, but you can download the NuGet packages from our website, register them, and use them. 

> [!Note]
> 
> If installing with the nuget packages, you will only get the packages. To get a similar experience to the one in setup.exe, you would also need to:
> 1. Download APIMate
>   * [APIMate for Windows](https://download.tmssoftware.com/flexcel/tools/net/ApiMate.zip)
>   * [APIMate for macOS arm64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate.dmg)
>   * [APIMate for Linux x64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate-linux-x64.tar.gz)
>   * [APIMate for Linux arm64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate-linux-arm64.tar.gz)
>   * [APIMate for Windows arm64](https://download.tmssoftware.com/flexcel/tools/net/ApiMate-win-arm64.zip)
> 2. Read the online help at https://doc.tmssoftware.com/flexcel/net/index.html. Note that if you want to register it so it comes out when you press F1, you will have to register that manually. Setup does it for you.
> 3. Get the examples from: https://github.com/tmssoftware/TMS-FlexCel.NET-demos
> 
> 


## Registering the FlexCel NuGet packages
If you installed FlexCel via setup.exe, then you don't need to do anything else: Setup should have registered the FlexCel NuGet packages for you. If you downloaded the NuGet packages directly, then you need to put them in a **private NuGet repository**.

> [!Important]
> 
> Because FlexCel is not open source, the FlexCel NuGet packages must be put inside a **private** repository that only people with a license can access it. Please don't put them in a public repository like nuget.org.


There are many ways to put FlexCel in a private repository, and depending on your needs you might find some better than others. You can read about it here: https://docs.microsoft.com/en-us/nuget/hosting-packages/overview

However, the simplest way is just to add the folder where the FlexCel NuGet packages are to the NuGet feeds. Even when https://docs.microsoft.com/en-us/nuget/hosting-packages/overview mentions putting them in a network share, **there is no need to share the folder**. You can use a simple not shared folder, and this is what the FlexCel Setup does. To do it manually when you are not using Setup.exe follow the steps below:

1. If you want to install from inside Visual Studio, go to Menu->Tools->NuGet Package Manager->Package Manager Console. If you don't have Visual Studio, you can install NuGet following the instructions in https://docs.microsoft.com/en-us/nuget/guides/install-nuget

2. Either from the Package Manager console, a command line prompt or a terminal, type:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">nuget</span><span style="color:#A31515;--shiki-dark:#CE9178"> sources</span><span style="color:#A31515;--shiki-dark:#CE9178"> Add</span><span style="color:#0000FF;--shiki-dark:#569CD6"> -name</span><span style="color:#A31515;--shiki-dark:#CE9178"> flexcel.tmssoftware.com</span><span style="color:#0000FF;--shiki-dark:#569CD6"> -Source</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;</span><span style="color:#A31515;--shiki-dark:#CE9178">path-to-where-the-flexcel-package-i</span><span style="color:#000000;--shiki-dark:#D4D4D4">s></span></span>
<span class="line"></span></code></pre>


So if for example the FlexCel package is at `C:\Users\adrian\Documents\TMSSoftware\FlexCelNET\nuget` your screen should look as follows:
<img alt = "package manager add sources" src = "../images/package-manager-add-sources.png" width = "770" height = "113"/>

> [!Note]
> 
> You can also visually manage your package sources by going to Menu->Tools->NuGet Package Manager->Package Manager Options:
> <img alt = "package manager options" src = "../images/package-manager-options.png" width = "631" height = "428"/>
> 
> But in this guide we preferred to focus on the command line way, because it allows you to register nuget sources even if Visual Studio is not available.


For uninstalling the source, just go to the package manager options and remove it, or type:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">nuget</span><span style="color:#A31515;--shiki-dark:#CE9178"> sources</span><span style="color:#A31515;--shiki-dark:#CE9178"> Remove</span><span style="color:#0000FF;--shiki-dark:#569CD6"> -name</span><span style="color:#A31515;--shiki-dark:#CE9178"> flexcel.tmssoftware.com</span></span>
<span class="line"></span></code></pre>


## Referencing the FlexCel NuGet packages
Once you have the nuget sources set up, either because you used setup.exe or because you [set them up manually](#registering-the-flexcel-nuget-packages), you need to reference them from your project. To do that, right-click your project, and select **Manage NuGet Packages**:

<img alt = "manage nuget packages" src = "../images/manage-nuget-packages.png" width = "299" height = "197"/>

Once in the package manager, follow the steps:
<img alt = "nuget reference flexcel" src = "../images/nuget-reference-flexcel.png" width = "1078" height = "442"/>
1. Select **Browse**
2. Select **All** as the package source.
3. Search for **FlexCel**
4. Select the TMS.FlexCel package.
5. Press Install.

> [!Note]
> 
> In step 2, you could have selected "**flexcel.tmssoftware.com**" as source instead of "**All**", to be able to find FlexCel faster. But if you selected flexcel.tmssoftware.com it wouldn't be able to resolve dependencies to other packages in nuget.org.
> 
> **So to be safe, make sure to select All and search for FlexCel, instead of selecting the flexcel.tmssoftware.com feed**


> [!Note]
> 
> Normally the only package you need to install is **TMS.FlexCel**. This package includes almost all the functionality in FlexCel. But when doing WinForms apps, there is an Excel previewer available in the **TMS.FlexCel.WinForms** package that you might also want to use. For WebForm apps, there is also a viewer which is available in the **TMS.FlexCel.WebForms** package.
> 
> The extra packages only work in Windows and in WinForms or WebForms apps. For all other kinds of apps, the only package that you need and can install is TMS.FlexCel.


## Manually Referencing FlexCel

If you prefer not to work with nuget packages, FlexCel setup also installs the dlls directly. Instead of adding the NuGet package, you can just right click in the "References" entry in your project, select "Add Reference" and manually add the FlexCel.dll that is needed for your platform and framework type.

> [!Note]
> 
> In Multiplatform .NET projects, you can't manually reference the assemblies and the only choice is via NuGet. This is because each platform will choose a different assembly from the nuget package.

