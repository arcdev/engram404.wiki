originally posted 2017-11-25 at https://engram404.net/screenshot-with-powershell/

Sure, you could use the PRTSC (Print Screen) key on your keyboard to grab the all of your desktop(s) or the ALT+PRTSC to grab just the current application, but then you still have to paste it somewhere and save. Of course, you could also use an app like SnagIt, but what fun is that?

Instead, we’ll use PowerShell.

(Really, I probably should’ve called this **Programmatically save your screen to a file** because you could easily translate this into a fully compiled app in .NET.)

Since I always use multiple monitors, the whole PRTSC key thing grabs waaaay too much content for me. So this is coded to grab only 1 of my monitors.  
Optionally, I’ve coded this using $PSBoundParameters [ref](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1#psboundparameters) to make the screen index variable optional; in which case, I grab each screen individually.

There are really 2 interesting bits in here:

*   `System.Windows.Forms.Screen.AllScreens` [[ref]](https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.screen.allscreens?view=netframework-4.7.1#System_Windows_Forms_Screen_AllScreens)
*   `System.Drawing.Graphics.CopyFromScreen` [[ref]](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.graphics.copyfromscreen?view=netframework-4.7.1#System_Drawing_Graphics_CopyFromScreen_System_Int32_System_Int32_System_Int32_System_Int32_System_Drawing_Size_System_Drawing_CopyPixelOperation_)

Basically we use the `AllScreens` property to select the correct screen which allows us to calculate the size of the image we’re about to create. Then, use the `CopyFromScreen` to snag it.

Note: because the Image and Graphics objects are `IDisposable`, we want to make sure we explicitly dispose of them.

```powershell
function Save-Screen([int] $screenIndex){
    
    if ($PSBoundParameters.ContainsKey('screenIndex') -eq $false){
        for ($idx = 0; $idx -lt [System.Windows.Forms.Screen]::AllScreens.Count; $idx++) {
            Save-Screen $idx
        }
        return;
    }

    $screen = [System.Windows.Forms.Screen]::AllScreens[$screenIndex]
    $width = $screen.Bounds.Width
    $height = $screen.Bounds.Height

    $sourceX = $screen.Bounds.X
    $sourceY = $screen.Bounds.Y

    $bmp = new-object System.Drawing.Bitmap $width, $height

    $g = [System.Drawing.Graphics]::FromImage($bmp)

    $g.CopyFromScreen($sourceX, $sourceY, 0, 0, $bmp.Size, [System.Drawing.CopyPixelOperation]::SourceCopy)

    $now = get-date -Format "yyyyMMdd-HHmmss"
    $file = "C:\Users\ROBERTAR\Pictures\screens\screen-$screenIndex-$now.png"
    $bmp.Save($file, [System.Drawing.Imaging.ImageFormat]::Png);
    Write-Host $file

    $g.Dispose();
    $g = $null;

    $bmp.Dispose();
    $bmp = $null;
}
```
Then you can call it repeatedly.

To save each screen:
```powershell
Save-Screen
```
To save a particular screen index (0 is shown here).

```powershell
Save-Screen 0
```
PS you can also grab the code snippet from [here](https://gitlab.com/snippets/1669506).