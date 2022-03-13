originally posted 2017-11-25 at https://engram404.net/list-installed-software-with-powershell/

Sometimes you just need list of all of the software installed on your Windows machine.  
As with anything, there's lots of ways to accomplish it, but the fastest one I've found is reading the Registry.  
Thus, I give you a PowerShell script that reads:

*   the local machine key (HKLM)
*   the local machine WOW key (HKLM)
*   the current user key (HKCU)
*   the current user WOW key (HKCU)

Nothing super-fancy and it only collects the most basic information:

*   `DisplayName` (or the key name, if there is no `DisplayName`)
*   `DisplayVersion`
*   `InstallDate`
*   `Publisher`
*   `Path` (the registry key path)

```powershell
cls
$paths = (
    'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall',
    'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall',
    'HKCU:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall'
    );
$report = new-object System.Collections.ArrayList

foreach($path in $paths){
    if (!(Test-Path $path)){
        continue;
    }

    $items = Get-ChildItem $path

    foreach($item in $items){
        $displayName = $item.GetValue('DisplayName');
        if ([string]::IsNullOrEmpty($displayName)){
            $displayName = $item.PSChildName;
        }
        [void]$report.Add([pscustomobject]@{
            'DisplayName' = $displayName;
            'DisplayVersion' = $item.GetValue('DisplayVersion');
            'InstallDate' = $item.GetValue('InstallDate');
            'Publisher' = $item.GetValue('Publisher');
            'Path' = (Join-Path $path $item.PSChildName);
        });
    }
}

# use this to print the report to console output
#$report | ft -AutoSize 

# use this to write to a file
$outfile = "c:\temp\installed-software-$([DateTime]::Now.ToString('yyyyMMdd-HHmmss')).txt";
$report | sort DisplayName | Export-Csv -NoTypeInformation -Delimiter "`t" -Path $outfile
Write-Host "wrote to $outfile"

# use this to automatically copy the saved file to the clipboard
#$outfile | clip
```
P.S. Here's [another way](https://blogs.technet.microsoft.com/heyscriptingguy/2011/11/13/use-powershell-to-quickly-find-installed-software/) to approach it.
