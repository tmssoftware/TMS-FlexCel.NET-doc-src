---
uid: TBaseImageProperties
description: TBaseImageProperties
---

# TBaseImageProperties Class

Image information, for headers and footers, normal images or objects in general\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class TBaseImageProperties</code></pre>

## Fields

|Name|Description|
|---|---|
|[FDefaultsToLocked&#8203;Aspect&#8203;Ratio](FDefaultsToLockedAspectRatio.md)|This variable must be set by the class inheriting this one\.<br />|


## Methods

|Name|Description|
|---|---|
|[Clone](Clone.md)|Returns a deep copy of the object\.<br />|
|[EqualValues](EqualValues.md)|Returns true if both instances of the objects contain the same values\. Instances might be different, this method will return if their values are equal\. Instances can be null\.<br />|


## Properties

|Name|Description|
|---|---|
|[BiLevel](BiLevel.md)|If true, the image will display in 2 color black and white\.<br />|
|[Brightness](Brightness.md)|Brightness of the image\. [FlxConsts.&#8203;Default&#8203;Brightness](../FlxConsts/DefaultBrightness.md) is the default Brightness\.<br />|
|[Contrast](Contrast.md)|Contrast of the image\. [FlxConsts.&#8203;Default&#8203;Contrast](../FlxConsts/DefaultContrast.md) is the default Contrast\.<br />|
|[CropArea](CropArea.md)|Cropping coordinates for the Image\.<br />|
|[DefaultSize](DefaultSize.md)|If true, the application is expected to choose the default size of the object\.<br />|
|[DefaultsToLocked&#8203;Aspect&#8203;Ratio](DefaultsToLockedAspectRatio.md)|This property returns true if the shape by default locks its aspect ratio\. Images do it, comments don't\.<br />You will normally not need to use this value\.<br />|
|[Disabled](Disabled.md)|If true, the object is disabled\.<br />|
|[FileName](FileName.md)|FileName of the image\. It sets/gets the original filename of the image before it was inserted\.<br />\(For example: c:\\image\.jpg\) It is not necessary to set this field, and when the image is not inserted from a file but pasted, Excel does not set it either\.<br />|
|[Gamma](Gamma.md)|Gamma of the image\. [FlxConsts.&#8203;Default&#8203;Gamma](../FlxConsts/DefaultGamma.md) is the default Gamma\.<br />|
|[Grayscale](Grayscale.md)|Image should be displayed in grayscale\.<br />|
|[Lock](Lock.md)|True if this image can't be selected when the sheet is protected\.<br />|
|[LockAspectRatio](LockAspectRatio.md)|Specifies whether the aspect ratio of a shape is locked from being edited\.<br />|
|[Macro](Macro.md)|Macro attached to the image\.<br />|
|[PreferRelativeSize](PreferRelativeSize.md)|Specifies whether the original size of an object is saved after reformatting\.<br />If true, the original size of the object is stored and all resizing is based on a  percentage of that original size\.  Otherwise, each resizing resets the scale to 100%\.<br />|
|[Print](Print.md)|If false, the image won't be printed\.<br />|
|[Published](Published.md)|Determines if the image should be published when sent to a server\. This only applies to charts\.<br />|
|[TransparentColor](TransparentColor.md)|Transparent Color\. [FlxConsts.&#8203;NoTransparent&#8203;Color](../FlxConsts/NoTransparentColor.md) \(~0L\) means no transparent color\.<br />|


