originally posted 2016-10-07 at https://engram404.net/how-to-disable-the-attach-security-warning-dialog-in-visual-studio/

In Visual Studio, when you try to attach to an already running process that is owned by another user account, Visual Studio prompts you with an **Attach Security Warning** with the text:

> Attaching to this process can potentially harm your computer.  
> If the information below looks suspicious or you are unsure, do not attach to this process.

![image](https://user-images.githubusercontent.com/7281420/158065366-d4800801-563d-43ed-a16d-b3398d1e9186.png)

Once in a while this isn’t bad, but when you have to do this repeatedly throughout the day, you get inured to it and don’t even see the dialog thereby becoming just a waste of time.

If this is something you do often, you may simply want to disable this dialog entirely.  
Fortunately, there’s already an MSDN article on it [here](https://msdn.microsoft.com/en-us/library/ms241736.aspx).

#### For those too lazy to go to the MSDN article, or read through it, just add this to your registry and restart VS. (Note: this is for VS2015)
```
HKEY\_CURRENT\_USER\\SOFTWARE\\Microsoft\\VisualStudio\\14.0\\Debugger  
keyname = DisableAttachSecurityWarning  
type = DWORD  
value = 1
```

#### For those who’d like a PowerShell script (adapted from this [one](https://blogs.technet.microsoft.com/heyscriptingguy/2015/04/02/update-or-add-registry-key-value-with-powershell/)):

```powershell
$path = 'HKCU:\\SOFTWARE\\Microsoft\\VisualStudio\\14.0\\Debugger';
$name = 'DisableAttachSecurityWarning';
$value = 2;

$container = Get-ItemProperty $path
if ($container.$name -eq $null){
    New-ItemProperty -Path $path -Name $name -Value $value -PropertyType DWORD
}
else{
    Set-ItemProperty -Path $path -Name $name -Value $value
}
```