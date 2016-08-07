##Basics
Var_masterpiece should work out of the box.

If you have the extension installed (https://chrome.google.com/webstore/detail/varmasterpiece/chfhddogiigmfpkcmgfpolalagdcamkl), then all you have to do is echo a vav_dump to the screen:

`<?php
   var_dump($arrayToDebug);
?>`

If the var_dump is the only thing on the screen, then var_masterpiece will automatically detect it, and beautify it.

![var_dump](http://imgur.com/ib8gtc6)

If there is other content on the page, then you should highlight the part that is from the var dump, right click, and select `var_dump here`

![var_dump menu](http://imgur.com/a/5bn1g)

##Advanced

There are some more advanced setting you can change in the options page.

Go to `chrome://extensions` in the address bar.
Click on var_masterpiece options ![var_masterpiece options](http://imgur.com/GNdRxEQ)

On this page you can change
* How the expand/collapse works
* Prevent var_masterpiece from automatically running if detects a var_dump
* Change colors of the variable types