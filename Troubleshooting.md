###NOT WORKING AS EXPECTED?

Many issues may be resolved by understanding how the script works. Please load the jquery-idleTimeout-for-testing.js on your site, and watch the console debug log. One way to do this is to use Mozilla Firefox https://www.mozilla.org/en-US/firefox/new/ with the firebug addon: http://getfirebug.com/ Jquery-idleTimeout-for-testing.js includes iframe functionality and is heavily commented.

###DEPENDENCIES MET?
Required - load before jquery-idleTimeout 
* JQuery version 1.7 or newer
* JQuery UI version 1.9 or newer
* Marcuswestin's store.js, version 1.3.4 or newer: https://github.com/marcuswestin/store.js

JQuery and JQuery UI may be loaded from Google's hosted libraries: 
https://developers.google.com/speed/libraries/devguide#jquery

Example:

`<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js" type="text/javascript"></script>`
`<script src="//ajax.googleapis.com/ajax/libs/jqueryui/1.11.3/jquery-ui.min.js" type="text/javascript"></script>`

###IFRAMES NOT WORKING?
For 'activity detection' within iframes to work, the content of iframes must be from the *same domain* (Same-Origin Policy). This means the page within the iframes must be use the same protocol, host and port. 

There are methods for 'relaxing' the same domain policy. Please read: http://en.wikipedia.org/wiki/Same-origin_policy

All iframes on the page should be 'tagged' with CSS class "jit-inspected". Iframes that do not meet the Same-Origin Policy are also 'tagged' with class "cross-site" by the jquery-idleTimeout. View the source of your site and inspect the iframes' class. 

If iframes are not tagged with "jit-inspected", perhaps they were dynamically inserted into the body of the page, and you didn't call the 'iframe recheck' function? See below.

**Dynamic Iframes - Iframes added after the page has loaded:**
* Iframes within JQuery UI Dialogs (popups) should be automatically added to 'activity detection'.
* Iframes added to the body of the page require an 'iframe recheck' function call. Please add this code to the same function that adds the iframe: *$.fn.idleTimeout().iframeRecheck();*

Please read and view the source of the iframe demo page: http://jillelaine.github.io/jquery-idleTimeout/iframe-demo.html

