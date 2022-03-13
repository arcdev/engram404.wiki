originally posted 2017-03-20 at https://engram404.net/copy-from-command-line-clip-exe/

Sure, how often to most of us work in the command-line anymore?

Probably not often. But, if you do, I've recently come across a nifty tool built in Windows: [clip](https://technet.microsoft.com/en-us/library/cc754731(v=ws.11).aspx).

The short version: anything you can see on stdin (that's pretty much anything that you see on the screen) can, instead, be sent copied to your clipboard and be pasted elsewhere.

Why would you use this?  Well, for me, most of the time I'm trying to work with lists of files (for some reason or another) and I end up doing this:

1.  `dir \*.foo /s > some-file.txt`
2.  open said file (`some-file.txt`) in a text editor and start working with
3.  delete said file later when I done with it – more likely this step doesn't happen until a year later when I'm cleaning up my filesystem

With clip, it's simplified to:

1.  `dir \*.foo /s | clip`
2.  paste the content in your editor of choice and move on

Yeah, you're not saving many steps, but you may find some fun uses (`findstr`, log files, etc.) This might even have some use in PowerShell...
