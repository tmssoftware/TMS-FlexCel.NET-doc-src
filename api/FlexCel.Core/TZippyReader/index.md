---
uid: TZippyReader
description: TZippyReader
---

# TZippyReader Class

Simple class for reading the contents of a zip file\. It can read from multiple files at the same time, but not multithreaded\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public class TZippyReader: IDisposable</code></pre>

## Constructors

|Name|Description|
|---|---|
|[TZippyReader](TZippyReader.md)|**Overloaded<br />**  [TZippyReader](TZippyReader.md#tzippyreadertzippyreader)<br />  [TZippyReader\(Boolean\)](TZippyReader.md#tzippyreadertzippyreaderboolean)<br />|


## Methods

|Name|Description|
|---|---|
|[Close](Close.md)|Frees the memory associated with the object, and if this class owns the stream, it will free the associated stream too\.<br />|
|[CopyStream](CopyStream.md)|Utility method\. Copies the stream from input to output\.<br />|
|[Dispose](Dispose.md)|**Overloaded<br />**  [Dispose](Dispose.md#tzippyreaderdispose)<br />  [Dispose\(Boolean\)](Dispose.md#tzippyreaderdisposeboolean)<br />|
|[ExtractFile](ExtractFile.md)|**Overloaded<br />**  [ExtractFile\(String, String\)](ExtractFile.md#tzippyreaderextractfilestring-string)<br />  [ExtractFile\(Int32, String\)](ExtractFile.md#tzippyreaderextractfileint32-string)<br />|
|[ExtractFileName](ExtractFileName.md)|Returns the filename part of a full zip path\. For example, if aFileName is 'test/&#8203;test2/&#8203;file1\.&#8203;zip' this method will return 'file1\.zip'|
|[ExtractFilePath](ExtractFilePath.md)|Returns the path part of a full zip path, including the trailing slash\. For example, if aFileName is 'test/&#8203;test2/&#8203;file1\.&#8203;zip' this method will return 'test/test2/'|
|[FileCount](FileCount.md)|Returns the number of files inside the zip file, including files in all folders\.<br />|
|[FileExists](FileExists.md)|Returns true if a file exists inside the zip file\.<br />|
|[GetFile](GetFile.md)|**Overloaded<br />**  [GetFile\(String\)](GetFile.md#tzippyreadergetfilestring)<br />  [GetFile\(Int32\)](GetFile.md#tzippyreadergetfileint32)<br />|
|[GetFileInfo](GetFileInfo.md)|**Overloaded<br />**  [GetFileInfo\(Int32\)](GetFileInfo.md#tzippyreadergetfileinfoint32)<br />  [GetFileInfo\(String\)](GetFileInfo.md#tzippyreadergetfileinfostring)<br />|
|[GetFileName](GetFileName.md)|Returns the filename for the file at position Index\.<br />|
|[IsZipValid](IsZipValid.md)|**Overloaded<br />**  [IsZipValid\(String\)](IsZipValid.md#tzippyreaderiszipvalidstring)<br />  [IsZipValid\(Stream\)](IsZipValid.md#tzippyreaderiszipvalidstream)<br />|
|[Open](Open.md)|**Overloaded<br />**  [Open\(String\)](Open.md#tzippyreaderopenstring)<br />  [Open\(Stream, Boolean\)](Open.md#tzippyreaderopenstream-boolean)<br />|
|[TryOpen](TryOpen.md)|Tries to open a zip file and load the contents\. If the file is invalid no Exception will be thrown\. Note that other exceptions like a disk read error will still be raised\. You can use this method instead of "if \(&#8203;TZippy&#8203;Reader\.&#8203;IsZip&#8203;Valid\(&#8203;stream\)&#8203;\) TZippyReader\.&#8203;Open\(&#8203;stream\)&#8203;" as it will be faster because it doesn't have to read the file twice\.<br />|


