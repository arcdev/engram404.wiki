originally posted 2019-03-09 at https://engram404.net/reverting-powershell-ises-focus-problem/

Feel free to skip to the end [How to fix your box](#howto)

It seems that in the April 2018 (1803) Windows 10 update Microsoft decided to basically _break_ PowerShell ISE so that whenever you do just about anything (like run a script, press F5, run a selection, press F8, create a new script tab) they’ve decided that the focus should go _elsewhere_. In the case of Run (F5 or F8) that means the focus goes from, let’s say in the Script Pane where you’re working, to the Console Pane where output would be. And, if you’re a keyboard user (like me), you have **no way** to get back to the Script Pane with the keyboard (other than hide & show it or do some gymnastics).

There’s even a great Feedback (User Voice) report [here](https://windowsserver.uservoice.com/forums/301869-powershell/suggestions/34212745-powershell-ise-win10-1803-cursor-swaping-panes-on)… that appears to have gone completely ignored.

I’ve had enough
===============

I fired up a VM with the previous version of Windows 10. Started up PowerShell ISE, and, since this _is_ .NET we’re talking about, I ran a simple command to get all of the loaded assemblies (and their locations):

```powershell
[System.AppDomain]::CurrentDomain.GetAssemblies() | Select-Object Location
```
(I’ll not list them all here, but there’s 70 or some of them.)  
I figured somewhere within this set of assemblies was **The Change** that some hateful person introduced. At the last, I considered that it might be possible to pull all of these assemblies (and possibly their related resources and other dependencies) to a local folder to have an older, running, _functional_ version of PowerShell ISE.

Next, I upgraded my VM to the dreaded 1803 (April 2018) release of Windows 10 and grabbed a snapshot of the VM (so I could put things back, if I really fouled them up).

I started by replacing _all_ of the assemblies to find out if this was even going to work. Short version: it did.

The next thought was to try to narrow it down to the minimum number of changes necessary to “fix” PowerShell ISE.

In the end, only 2 files needed to be replaced with their older counterparts:

*   `powershell_ise.exe`
*   `Microsoft.PowerShell.GPowerShell.dll`

I actually _suspect_ that `Microsoft.PowerShell.GPowerShell.dll` is where the problem lies, but the newer version of `powershell_ise.exe` didn’t like the older version of `GPowerShell`.

How to fix your box
===================

1.  take ownership of these 2 files and grant **Administrators** permission to modify them.  
    You can run through a bunch of UI stuff or fire up a Command Prompt **As Administrator** and run these commands:

```sh
takeown /f "C:windowssystem32WindowsPowerShellv1.0powershell.exe" /a
takeown /f "C:WindowsMicrosoft.NETassemblyGAC_MSILMicrosoft.PowerShell.GPowerShellv4.0_3.0.0.0__31bf3856ad364e35Microsoft.PowerShell.GPowerShell.dll" /a

cacls "C:windowssystem32WindowsPowerShellv1.0powershell.exe" /e /p administrators:f
cacls "C:WindowsMicrosoft.NETassemblyGAC_MSILMicrosoft.PowerShell.GPowerShellv4.0_3.0.0.0__31bf3856ad364e35Microsoft.PowerShell.GPowerShell.dll" /e /p administrators:f
```
2.  replace the files with their older counterparts

if you trust me…
================

(No warranty either express or implied)  
Go to my GitHub project -> [revert-powershellise](https://github.com/arcdev/revert-powershellise), clone it, and run `revert.bat` from an **Administrator** Command Prompt.

### Share this:

*   [Click to share on Twitter (Opens in new window)](https://engram404.net/reverting-powershell-ises-focus-problem/?share=twitter "Click to share on Twitter")
*   [Click to share on Facebook (Opens in new window)](https://engram404.net/reverting-powershell-ises-focus-problem/?share=facebook "Click to share on Facebook")
*   [Click to share on Pocket (Opens in new window)](https://engram404.net/reverting-powershell-ises-focus-problem/?share=pocket "Click to share on Pocket")
*   [Click to share on Reddit (Opens in new window)](https://engram404.net/reverting-powershell-ises-focus-problem/?share=reddit "Click to share on Reddit")

### _Related_

Categories: [Uncategorized](https://engram404.net/category/uncategorized/)

### One Reply to “Reverting PowerShell ISE’s focus problem”

1.  ![](https://secure.gravatar.com/avatar/d04f51764ee0aa9d701ab1a5be14172d?s=56&d=retro&r=g) **Alex** says:
    
    [2019-04-09 at 12:59](https://engram404.net/reverting-powershell-ises-focus-problem/#comment-25)
    
    Hello.  
    Windows 10 v.1809 – after fixing ISE not starting.  
    Thanks for backing up my files.
    

Comments are closed.

Post navigation
---------------

[Previous Post: Swagger in ASP.NET Core](https://engram404.net/swagger-in-asp-net-core/)

### I’m watching you…

![avatar](/images/avatar-with-back-head-tilt-20160420-154px.png) ![avatar-blink](/images/avatar-with-back-head-tilt-20160420-blink-154px.png) (function(jQuery, undefined) { var $img, srcOpen, srcClosed, minBlink, maxBlink; function init() { minBlink = 3000; maxBlink = 6000; $img = jQuery("#img-custom-avatar"); srcOpen = $img.attr("src"); srcClosed = jQuery("#img-custom-avatar-blink").attr("src"); nextBlink(); } function blink() { $img.attr("src", srcClosed); setTimeout(function() { $img.attr("src", srcOpen); nextBlink(); }, 100); } function nextBlink() { var nextBlinkInMilliseconds; nextBlinkInMilliseconds = getRandom(minBlink, maxBlink); setTimeout(blink, nextBlinkInMilliseconds); } // Returns a random number between min (inclusive) and max (exclusive) function getRandom(min, max) { return Math.random() \* (max - min) + min; } jQuery(init); })(jQuery);

### Recent Posts

*   [Reverting PowerShell ISE’s focus problem](https://engram404.net/reverting-powershell-ises-focus-problem/)
*   [Swagger in ASP.NET Core](https://engram404.net/swagger-in-asp-net-core/)
*   [The Dependency Iceberg](https://engram404.net/the-dependency-iceberg/)
*   [HOWTO Permanently Run as Administrator in Win10](https://engram404.net/howto-permanently-run-as-administrator-in-win10/)
*   [Screenshot with PowerShell](https://engram404.net/screenshot-with-powershell/)

### Recent Comments

*   Alex on [Reverting PowerShell ISE’s focus problem](https://engram404.net/reverting-powershell-ises-focus-problem/#comment-25)
*   chris on [Copy from command-line – clip.exe](https://engram404.net/copy-from-command-line-clip-exe/#comment-15)
*   arcticdev on [How To Request UAC (User Account Control) Elevated Permissions](https://engram404.net/how-to-request-uac-user-account-control-elevated-permissions/#comment-14)
*   chris on [How To Request UAC (User Account Control) Elevated Permissions](https://engram404.net/how-to-request-uac-user-account-control-elevated-permissions/#comment-11)
*   arcticdev on [Blinking avatar – fun or creepy?](https://engram404.net/blinking-avatar-fun-or-creepy/#comment-8)

### Archives

*   [March 2019](https://engram404.net/2019/03/)
*   [November 2018](https://engram404.net/2018/11/)
*   [February 2018](https://engram404.net/2018/02/)
*   [November 2017](https://engram404.net/2017/11/)
*   [May 2017](https://engram404.net/2017/05/)
*   [April 2017](https://engram404.net/2017/04/)
*   [March 2017](https://engram404.net/2017/03/)
*   [January 2017](https://engram404.net/2017/01/)
*   [October 2016](https://engram404.net/2016/10/)
*   [July 2016](https://engram404.net/2016/07/)
*   [June 2016](https://engram404.net/2016/06/)
*   [May 2016](https://engram404.net/2016/05/)
*   [April 2016](https://engram404.net/2016/04/)

### Tags

[AutoHotKey](https://engram404.net/tag/autohotkey/) [brain-dump](https://engram404.net/tag/brain-dump/) [c#](https://engram404.net/tag/c/) [certificates](https://engram404.net/tag/certificates/) [CommandLine](https://engram404.net/tag/commandline/) [debug](https://engram404.net/tag/debug/) [Extension](https://engram404.net/tag/extension/) [github](https://engram404.net/tag/github/) [iis](https://engram404.net/tag/iis/) [JavaScript](https://engram404.net/tag/javascript/) [jQuery](https://engram404.net/tag/jquery/) [jsFiddle](https://engram404.net/tag/jsfiddle/) [log4net](https://engram404.net/tag/log4net/) [moq](https://engram404.net/tag/moq/) [MSUnit](https://engram404.net/tag/msunit/) [nuget](https://engram404.net/tag/nuget/) [Paint.NET](https://engram404.net/tag/paint-net/) [PInvoke](https://engram404.net/tag/pinvoke/) [PowerShell](https://engram404.net/tag/powershell/) [Registry](https://engram404.net/tag/registry/) [review](https://engram404.net/tag/review/) [security](https://engram404.net/tag/security/) [SQL](https://engram404.net/tag/sql/) [ssl](https://engram404.net/tag/ssl/) [tdd](https://engram404.net/tag/tdd/) [tls](https://engram404.net/tag/tls/) [tools](https://engram404.net/tag/tools/) [UnitTesting](https://engram404.net/tag/unittesting/) [Visual Studio](https://engram404.net/tag/visual-studio/) [Win32](https://engram404.net/tag/win32/) [Windows](https://engram404.net/tag/windows/) [WinForms](https://engram404.net/tag/winforms/) [WordPress](https://engram404.net/tag/wordpress/)

### Meta

*   [Register](https://engram404.net/wp-login.php?action=register)
*   [Log in](https://engram404.net/wp-login.php)
*   [Entries feed](https://engram404.net/feed/)
*   [Comments feed](https://engram404.net/comments/feed/)
*   [WordPress.org](https://wordpress.org/)

[](#)

*   [CrossHairOverlay project](https://engram404.net/crosshairoverlay-project/)
*   [Tool Chest](https://engram404.net/tool-chest/)

[fFengShui Theme](https://tishonator.com/product/ffengshui "ffengshui Theme") powered by [WordPress](https://wordpress.org/ "WordPress")

window.WPCOM_sharing_counts = {"https:\/\/engram404.net\/reverting-powershell-ises-focus-problem\/":472}; (function(){ var corecss = document.createElement('link'); var themecss = document.createElement('link'); var corecssurl = "https://engram404.net/wp-content/plugins/syntaxhighlighter/syntaxhighlighter3/styles/shCore.css?ver=3.0.9b"; if ( corecss.setAttribute ) { corecss.setAttribute( "rel", "stylesheet" ); corecss.setAttribute( "type", "text/css" ); corecss.setAttribute( "href", corecssurl ); } else { corecss.rel = "stylesheet"; corecss.href = corecssurl; } document.head.appendChild( corecss ); var themecssurl = "https://engram404.net/wp-content/plugins/syntaxhighlighter/syntaxhighlighter3/styles/shThemeRDark.css?ver=3.0.9b"; if ( themecss.setAttribute ) { themecss.setAttribute( "rel", "stylesheet" ); themecss.setAttribute( "type", "text/css" ); themecss.setAttribute( "href", themecssurl ); } else { themecss.rel = "stylesheet"; themecss.href = themecssurl; } document.head.appendChild( themecss ); })(); SyntaxHighlighter.config.strings.expandSource = '+ expand source'; SyntaxHighlighter.config.strings.help = '?'; SyntaxHighlighter.config.strings.alert = 'SyntaxHighlighter\n\n'; SyntaxHighlighter.config.strings.noBrush = 'Can\'t find brush for: '; SyntaxHighlighter.config.strings.brushNotHtmlScript = 'Brush wasn\'t configured for html-script option: '; SyntaxHighlighter.defaults['pad-line-numbers'] = false; SyntaxHighlighter.defaults['toolbar'] = false; SyntaxHighlighter.all(); // Infinite scroll support if ( typeof( jQuery ) !== 'undefined' ) { jQuery( function( $ ) { $( document.body ).on( 'post-load', function() { SyntaxHighlighter.highlight(); } ); } ); } /\* <![CDATA[ \*/ var WPGroHo = {"my_hash":""}; /\* ]]> \*/ /\* <![CDATA[ \*/ var sharing_js_options = {"lang":"en","counts":"1","is_stats_active":"1"}; /\* ]]> \*/ var windowOpen; jQuery( document.body ).on( 'click', 'a.share-twitter', function() { // If there's another sharing window open, close it. if ( 'undefined' !== typeof windowOpen ) { windowOpen.close(); } windowOpen = window.open( jQuery( this ).attr( 'href' ), 'wpcomtwitter', 'menubar=1,resizable=1,width=600,height=350' ); return false; }); var windowOpen; jQuery( document.body ).on( 'click', 'a.share-facebook', function() { // If there's another sharing window open, close it. if ( 'undefined' !== typeof windowOpen ) { windowOpen.close(); } windowOpen = window.open( jQuery( this ).attr( 'href' ), 'wpcomfacebook', 'menubar=1,resizable=1,width=600,height=400' ); return false; }); var windowOpen; jQuery( document.body ).on( 'click', 'a.share-pocket', function() { // If there's another sharing window open, close it. if ( 'undefined' !== typeof windowOpen ) { windowOpen.close(); } windowOpen = window.open( jQuery( this ).attr( 'href' ), 'wpcompocket', 'menubar=1,resizable=1,width=450,height=450' ); return false; }); _stq = window._stq || []; _stq.push([ 'view', {v:'ext',j:'1:8.2.4',blog:'110825114',post:'472',tz:'-4',srv:'engram404.net'} ]); _stq.push([ 'clickTrackerInit', '110825114', '472' ]);