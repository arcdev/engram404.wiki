originally posted 2016-04-28

Skip to the code, or continue reading the story…

I'm using Alex Gorbatchev’s [SyntaxHighlighter](http://alexgorbatchev.com/SyntaxHighlighter/) for the various code snippets here.  The one thing it seems to be missing is a ‘copy’ function – one button to copy the entire content of the code snippet.

Years ago the only way to copy content to the clipboard from a browser (automatically) was to use something like Adobe Flash. [shudder]  I started to look to see if there was a current option.  And there is!  MDN documents a function:

[`Document.execCommand()`](https://developer.mozilla.org/en-US/docs/Web/API/Document/execCommand)

Caveat emptor – apparently, this specification is still considered in "draft" and may not be compatible with all browser.  MDN claims it’s compatible with Chrome, Firefox, IE9, and Opera.  That’s good enough for me, but we’ll address that later (using [`document.queryCommandSupported`](https://developer.mozilla.org/en-US/docs/Web/API/Document/queryCommandSupported)). By the way – it also claims Safari doesn’t support it.

If we assume that the user has already highlighted (selected) what they want to copy, then this is simple:
```js
document.execCommand("copy");
```

Well, that only sorta helps a little.  Plus, it kinda defeats the purpose.  If the user has already highlighted what they want, then performing a copy operation is simple.

Let’s see if there’s an option.  Yup – MDN to the rescue: Selection  (again, flagged as “experimental”)

That helps some, but we need to be able to select a particular Range.  So let’s put some of this together.

This snippet:

* finds a node (using jQuery)
* selects its contents
* copies it
* remove the selection

```js
var nodeToCopy = jQuery(".container").last()[0];
 
var range = document.createRange();
range.selectNode(nodeToCopy);
 
var selection = document.getSelection();
selection.addRange(range);
 
var success = document.execCommand("copy");
selection.removeAllRanges();
```

Seems that’s about it, right?  Well, not quite… if the user has already highlighted (selected) something, this will probably throw an exception (because [`selection.addRange`](https://developer.mozilla.org/en-US/docs/Web/API/Selection/addRange) usually can’t support non-contiguous ranges).

We can clear the current selection with selection.removeAllRanges, but that’s not very nice of us.  So let’s store off the previous selection and put it back after we’re done.  The JavaScript should execute so fast (these days) that the user will never notice.