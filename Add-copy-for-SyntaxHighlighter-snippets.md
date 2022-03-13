originally posted 2016-04-28

Skip to the code, or continue reading the story…

I’m using Alex Gorbatchev’s [SyntaxHighlighter](http://alexgorbatchev.com/SyntaxHighlighter/) for the various code snippets here.  The one thing it seems to be missing is a ‘copy’ function – one button to copy the entire content of the code snippet.

Years ago the only way to copy content to the clipboard from a browser (automatically) was to use something like Adobe Flash. [shudder]  I started to look to see if there was a current option.  And there is!  MDN documents a function:

[Document.execCommand()](https://developer.mozilla.org/en-US/docs/Web/API/Document/execCommand)

Caveat emptor – apparently, this specification is still considered in "draft" and may not be compatible with all browser.  MDN claims it’s compatible with Chrome, Firefox, IE9, and Opera.  That’s good enough for me, but we’ll address that later (using [document.queryCommandSupported](https://developer.mozilla.org/en-US/docs/Web/API/Document/queryCommandSupported)). By the way – it also claims Safari doesn’t support it.

If we assume that the user has already highlighted (selected) what they want to copy, then this is simple:
`document.execCommand("copy");`