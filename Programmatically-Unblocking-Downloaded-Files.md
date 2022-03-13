originally posted 2017-01-18 at https://engram404.net/programmatically-unblocking-downloaded-files/

update (2019-03-09)
===================

Apparently, there’s a much easier way. 🙂

Use the PowerShell command: `Unblock-File`  
Checkout the Docs [here](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/unblock-file?view=powershell-6)

original article
================

Download a file on a current version of Windows and, inevitably, it will be blocked in some form.  
For many file types this “block” doesn’t really matter, but for others it can either trigger the User Account Control prompt (for files like EXE) or might not even let the file work (for files like CHM, (compiled help html files)).

You can check to see if a file is blocked by looking at the file properties. In which case, you’ll see something like this:  
![image](https://user-images.githubusercontent.com/7281420/158066770-b01ebbd0-ad3b-42d6-b348-817ecec35a12.png)
Normally, we just check the **Unblock** box, click **OK** and move on. But I wanted to know if (and how) this could be done programmatically.

To the bat cave Google!
-----------------------

After some research it seems that Windows uses an [NTFS](https://en.wikipedia.org/wiki/NTFS) feature called [Alternate Data Streams](https://en.wikipedia.org/wiki/NTFS#Alternate_data_streams_.28ADS.29) to add a special stream indicating the Zone.Identifier of this file.  
You can inspect one of these by using a command prompt like:
```
more < 7z1604-x64.exe:Zone.Identifier
```
And an example output:
```
[ZoneTransfer]
ZoneId=3
```
In this case, Zone 3 is “INTERNET”. (see `URLZONE` later)

The simplest way to fix this is to empty this `Zone.Identifier` stream.  
Let’s use a command prompt to do that:

```
type nul > 7z1604-x64.exe:Zone.Identifier
```
It’s cheap. It’s simple. It’s built-in.  
But it still leaves the stream present.

Ok, how about a tool?
---------------------

Conveniently, Mark Russinovich of [Sysinternals](https://technet.microsoft.com/en-us/sysinternals/bb545021.aspx) fame, created one a long time ago called [Streams](https://technet.microsoft.com/en-us/sysinternals/streams.aspx).  
And it works just fine:
```
streams -d 7z1604-x64.exe:Zone.Identifier
```
By the way, the writeup on the Streams page says:

> Streams makes use of an undocumented native function for retrieving file stream information.

This isn’t technically true anymore. I’m not sure which native function(s) his tool uses, but there are two documented ones now that should do the trick:  
[FindFirstStreamW](https://msdn.microsoft.com/en-us/library/aa364424(VS.85).aspx)  
[FindNextStreamW](https://msdn.microsoft.com/en-us/library/aa364430(VS.85).aspx)  
Of course, that means using P/Invoke if you’re in C# or some other managed language.  
Let’s skip that for now.

### A quick side trip since we’re on the topic of alternate data streams.

How do I know what streams a file has?  
Conveniently, I found [this nice little write-up](https://blogs.technet.microsoft.com/askcore/2013/03/24/alternate-data-streams-in-ntfs/) that shows how to use PowerShell to list the streams, get their content, and even update their content.  
A quick summary:  
List all of the streams and their sizes:
```powershell
Get-Item -Path D:\\temp\\down\\sample.exe -Stream \* | Select Stream, Length

Stream           Length
------           ------
:$DATA          1381582
Zone.Identifier      26
```
Print the contents of an ADS:
```powershell
Get-Content -Path D:\\temp\\down\\sample.exe -Stream Zone.Identifier
\[ZoneTransfer\]
ZoneId=3
```
Set the content of an ADS:
```powershell
Set-Content -Path D:\\temp\\down\\sample.exe -Stream Zone.Identifier -Value "\[ZoneTransfer\]\`r\`nZoneId=2"
```
Now, back to our regularly scheduled program…
---------------------------------------------

So we can list the streams and see their content, and even update the streams, but how do we delete them?  
Again, we can use a native method [DeleteFile](https://msdn.microsoft.com/en-us/library/aa363915(v=vs.85).aspx).  
We’ll reference P/Invoke.net for the DllImport statement [here](http://pinvoke.net/default.aspx/kernel32/DeleteFile.html).
```cs
[System.Runtime.InteropServices.DllImport("kernel32.dll", SetLastError = true)]
[return: System.Runtime.InteropServices.MarshalAs(System.Runtime.InteropServices.UnmanagedType.Bool)]
static extern bool DeleteFile(string lpFileName);

static void Main(string[] args)
{
    var success = DeleteFile(@"d:tempdownsample.exe:Zone.Identifier");
}
```
And this works swimmingly. But I can’t help feeling “dirty.” We’re using an implementation detail which _could_ be changed in the future. Is there a supported way?

A better way
------------

The supported method for working with these Zone Identifiers is with the [Persistent Zone Identifier object](https://msdn.microsoft.com/en-us/library/ms537029(VS.85).aspx). It implements two interfaces that we need to get our hands on: [IPersistFile](https://msdn.microsoft.com/en-us/library/windows/desktop/ms687223(v=vs.85).aspx) and [IZoneIdentifier](https://msdn.microsoft.com/en-us/library/ms537032(v=vs.85).aspx).

Fortunately, for us IPersistFile is already available in .NET in the System.Runtime.InteropServices.ComTypes namespace [here](https://msdn.microsoft.com/en-us/library/system.runtime.interopservices.comtypes.ipersistfile(v=vs.110).aspx).

That leaves us with IZoneIdentifier.  
The documentation states that it’s defined in urlmon.h. (I always have the hardest time finding these header files, but this one was already present for me at C:\\Program Files (x86)\\Windows Kits\\10\\Include\\10.0.14393.0\\um.) That leaves translating C++ into C# code.

How I went from:
```c
MIDL\_INTERFACE("cd45f185-1b21-48e2-967b-ead743a8914e")
IZoneIdentifier : public IUnknown
{
public:
virtual HRESULT STDMETHODCALLTYPE GetId(
/\* \[out\] \*/ \_\_RPC\_\_out DWORD \*pdwZone) = 0;

virtual HRESULT STDMETHODCALLTYPE SetId(
/\* \[in\] \*/ DWORD dwZone) = 0;

virtual HRESULT STDMETHODCALLTYPE Remove( void) = 0;

};
```
to this:
```cs
[ComImport]
[Guid("cd45f185-1b21-48e2-967b-ead743a8914e")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IZoneIdentifier //: IUnknown
{
	int GetId(out URLZONE pdwZone);
	int SetId(URLZONE dwZone);
	int Remove();
}
```
is an entirely different (set of) topic(s) – but it’s probably fairly straightforward if you know/remember any C++.

If you noticed in the `IZoneIdentifier`, there’s a method called Remove that looks like promising.  
Let’s write some (C#) code.

First, let’s tell .NET how to find the `PersistentZoneIdentifier` object:

```cs
[ComImport]
[Guid("0968e258-16c7-4dba-aa86-462dd61e31a3")] // HKEY\_CLASSES\_ROOT\\Wow6432Node\\AppID\\{0968e258-16c7-4dba-aa86-462dd61e31a3}
// this is a ComImport so we don't actually implement the interfaces
public class PersistentZoneIdentifier //: IZoneIdentifier, IPersistFile
{
}

Next, let’s start using it:
```cs
// need to cast because we can't directly implement the interface in C# code
var persistFile = (IPersistFile) new PersistentZoneIdentifier();
persistFile.Load(filename, (int) (STGM.READWRITE | STGM.SHARE_EXCLUSIVE));

// need to cast because we can't directly implement the interface in C# code
var zoneId = (IZoneIdentifier) persistFile;
var removeResult = zoneId.Remove();

persistFile.Save(filename, true);

Marshal.ReleaseComObject(persistFile);
Marshal.ReleaseComObject(zoneId);
```
Note: this is a really brief and rather “fragile” implementation, but it gets the point across.

And that’s about it.  
If you want a full-blown implementation as both a library and a console app along with the definitions for STGM and URLZONE, check out my GitHub project: [UnblockFiles](https://github.com/arcdev/UnblockFiles).

### Shout-outs

This [stackoverflow article](https://stackoverflow.com/questions/6374673/unblock-file-from-within-net-4-c-sharp) got me started.  
citizenmatt’s code on GitHub([here](https://github.com/citizenmatt/UnblockZoneIdentifier)) helped quite a bit, too.