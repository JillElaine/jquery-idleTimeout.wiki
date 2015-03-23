###GENERAL INFORMATION
Iframes can contain forms, photo galleries, and so forth. It's important to detect activity within them.

Jquery-IdleTimeout can detect activity within iframes on your site, including iframes within JQuery dialogs, nested iframes and iframes inserted dynamically into the body of the page.

Many WYSIWYG editors, such as TinyMCE and CKEditor, put their editable text area within iframes. Additionally, these WYSIWYG editors are often dynamically inserted into the page. Please read the DYNAMIC IFRAMES section below.

###IFRAMES - SAME-ORIGIN POLICY
For 'activity detection' within iframes to work, the content of iframes must be from the same domain (Same-Origin Policy). This means the page within the iframes must be use the same protocol, host and port.

There are methods for 'relaxing' the same-origin policy. Please read: http://en.wikipedia.org/wiki/Same-origin_policy


###IFRAMES DEMO
View the source of this page for examples: http://jillelaine.github.io/jquery-idleTimeout/iframe-demo.html

###HOW IT WORKS
The addition of 'activity detection' to iframes is tricky. Iframes on the page must first be found, and then an 'activity event' listener is added to each iframe. This allows activity detected within the iframe to 'bubble' to the parent page.

###DYNAMIC IFRAMES
Iframes that are added to the page *AFTER* the page loads require an 'iframe recheck'. In other words, the new iframes must first be 'found', and then the 'activity event' listener is added to them (assuming they meet the Same-Origin Policy).

**Dynamic iframes within Jquery dialogs** are *automatically* checked for iframes. The script 'listens' for new dialogs and initiates an 'iframe recheck' every time a dialog is opened.

**Iframes added to the body of the page** require a manual 'iframe recheck'. Please add this snippet of code to run after the function that inserts the iframe: **$.fn.idleTimeout().iframeRecheck()**.

**Example:**

`<input type="button" value="Insert New Iframe" onclick='$("#iframe_id").append("<iframe src=\"iframe-same-origin-child.html\"></iframe>");$.fn.idleTimeout().iframeRecheck();'>`

###IFRAME ISSUES
Iframe functionality and enhancement was added after two issues were submitted.
https://github.com/JillElaine/jquery-idleTimeout/issues/5 (basic functionality)
https://github.com/JillElaine/jquery-idleTimeout/issues/14 (dynamically created iframes)