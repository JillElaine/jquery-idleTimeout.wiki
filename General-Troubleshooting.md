###NOT WORKING AS EXPECTED?

Many issues may be resolved by understanding how the script works. Please load the jquery-idleTimeout-for-testing.js on your site, and watch the console debug log. 

One way to do this is to use Mozilla Firefox https://www.mozilla.org/en-US/firefox/new/ with the Firebug addon: http://getfirebug.com/ Jquery-idleTimeout-for-testing.js includes iframe functionality and is heavily commented. You can learn quite a bit by reading the code.

###TYPO OR CODE SYNTAX PROBLEM?
Many issues can be traced to a typo, misspelling, missing semi-colon, or code syntax problem. If you've been staring at the code for a while and can't find the problem, get a friend to look or try again in the morning: a fresh pair of eyes is good!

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

Typically, all four scripts (jquery, jquery-ui, store, and jquery-idleTimeout) should be loaded on your site's main page or on your site's 'login' page. You do not need to load these scripts multiple times: loading them multiple times can create problems. 

Use a browser like Mozilla Firefox with the developer Firebug addon to check that these four scripts are loaded and available on your page.

###JQUERY-IDLETIMEOUT SCRIPT CALLED?
Typically, you would call the jquery-idleTimeout script in a 'document ready' function on your main or login page. You do not need to call idleTimeout multiple times. Once it's loaded, it should be available. Use something like Firefox and Firebug to check.

Example:

`  $(document).ready(function () {`
    `$(document).idleTimeout({`
      `redirectUrl:  '/logout' // redirect to this url. Set this value to YOUR site's logout page.`
    `});`
  `});`

###IFRAMES NOT WORKING?
Please read the iframes wiki page for help with iframes:
https://github.com/JillElaine/jquery-idleTimeout/wiki/Iframes---Information-&-Troubleshooting