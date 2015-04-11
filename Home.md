###WIKI PAGES
Please read all the jquery-idleTimeout Wiki Pages. Note the wiki navigation on the right.

###WHY USE THIS PLUGIN
Websites that track the 'idleness' (inactivity) of a user need a way to track the user's activity within **all** the user's open windows and tabs. 

Imagine the situation where a user is forcibly 'logged out' on one tab (due to inactivity on that one tab) and, meanwhile, the user (who has not been notified of the forcible logout) is busily working on a complex online form on **a different** tab within the same site. When this poor user finishes the form, it cannot be submitted because the user has been logged out! Arrgh!

To prevent this situation, all open windows and tabs within the same site must stay in synch. A user's activity anywhere within the site must be tracked. If the user is truly inactive everywhere, a warning notice should appear on all windows and tabs before the forcible logout of the user. This plugin keeps a site's windows and tabs in synch thanks to another plugin, [store.js](https://github.com/marcuswestin/store.js).

###HOW IT WORKS
The best way to understand how the idleTimeout script works is to load the *[jquery-idleTimeout-for-testing.js](https://github.com/JillElaine/jquery-idleTimeout/blob/master/jquery-idleTimeout-for-testing.js)* on your site, and watch the console debug log. One way to do this is to use [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/) with the Firebug web developer addon: http://getfirebug.com/ 

*Jquery-idleTimeout-for-testing.js* includes iframe functionality and is heavily commented. You can learn quite a bit just by reading the [code](https://github.com/JillElaine/jquery-idleTimeout/blob/master/jquery-idleTimeout-for-testing.js).

###USAGE
**Dependencies**
* JQuery core version 1.7 or newer
* JQuery UI version 1.9 or newer
* store.js - https://github.com/marcuswestin/store.js - version 1.3.4 or newer

Choose the best jquery-idleTimeout script for your situation. Load the three scripts listed above _before_ you load one of the jquery-idleTimeout scripts. You may choose to load JQuery core and JQuery UI from [Google's Hosted Libraries](https://developers.google.com/speed/libraries/devguide#jquery).

Next call the jquery-idleTimeout script in a '[document ready](http://learn.jquery.com/using-jquery-core/document-ready/)' function. Set the jquery-idleTimeout configuration variable, *'redirectUrl'*, to your site's logout page. This is the only variable you must set: all other variables may be left at their default values.

**Example 'document ready':**

```Javascript
  $(document).ready(function () {
    $(document).idleTimeout({
      redirectUrl:  '/logout' // redirect to this url. Set this value to YOUR site's logout page.
    });
  });
```
Information on all the public configuration variables here: https://github.com/JillElaine/jquery-idleTimeout/wiki/Public-Configuration-Variables

To create a demo test page on your site, copy & paste the example.html code into a page on your site.
https://github.com/JillElaine/jquery-idleTimeout/blob/master/example.html

###PROBLEMS?
Please read the [GENERAL TROUBLESHOOTING](https://github.com/JillElaine/jquery-idleTimeout/wiki/General-Troubleshooting) and [IFRAMES INFORMATION & TROUBLESHOOTING](https://github.com/JillElaine/jquery-idleTimeout/wiki/Iframes---Information-&-Troubleshooting) pages.

###REQUEST FOR INPUT
If you have a suggestion, question or problem, please submit an issue or send an email. Your feedback helps to improve this plugin!