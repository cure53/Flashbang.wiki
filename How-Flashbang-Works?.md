#### Detection of FlashVars

+ [Runtime detection](https://github.com/cure53/Flashbang/wiki/Runtime-detection-of-flashVars)
+ [Static detection](https://github.com/cure53/Flashbang/wiki/Static-detection-of-flashVars)

**PS** Ideally static analysis must catch a variable before runtime does, but this is not always the case. i.e consider cases like dynamic variable calculation, obfuscation etc..
**PPS** Both these methods are always running irrespective of detection mode for max coverage.

#### Detection Modes

Flashbang involves two detection modes

+ **Simple** - File is loaded into shumway and wait for some time (or) frames
+ **Complex** - File is loaded into shumway and [events are generated on display objects](https://github.com/cure53/Flashbang/wiki/Event-generation-on-display-Objects) after certain time (or) certain number of frames.

**NOTE:** Simple is the default mode, but complex mode can be used by passing **complexDetection=true** in the inspector url.

#### Detection of sink calls

There are certain sinks which can be abused for xss when unsanitized user input is fed to them. Some sinks can be seen [here](https://code.google.com/p/doctype-mirror/wiki/ArticleFlashSecurity). Flashbang proxies those calls to determine if user supplied data is ending up in those sinks.

+ So, we carefully store the data and the sink it ends up using `console.logSinkCall`
+ At the end of the run, **Controller** checks if any user supplied flashVar data is present
+ We display the matches as vulnerable sink calls


#### Joining Pieces

The whole data of flashVars and their sinks is used to determine the type of payloads that can be used for testing.


#### Implementation

The main flashbang file uses iframes to load a flash file into (a tweaked) shumway inspector. The exact steps are

+ A hidden iframe of the shumway inspector is [created](https://github.com/cure53/Flashbang/blob/master/src/js/classes/Controller.js#L13) and [two callbacks](https://github.com/cure53/Flashbang/blob/master/src/js/classes/Controller.js#L22L23) are added. One to know when the iframe is fully loaded and other to know the information collected in the iframe & close it.
+ The iframe loaded callback is called once all the files related to inspector are loaded. This callback is used to load the flash file into the inspector. It can be seen [here](https://github.com/cure53/Flashbang/blob/master/src/js/classes/Controller.js#L135).
+ The other callback (for info collected) is [added](https://github.com/cure53/Flashbang/blob/master/shumway/examples/inspector/js/classes/FlashbangController.js#L86) to the **SWFController** in such a way that it is called after the flash file has played for certain number of frames. Once the information is passed on to the parent window through this callback, the iframe is closed.
+ What if shumway is unable to process a flash file, so it will never be able to play it. So the info collecting callback will never be called. So the parent window will never close the iframe. In order to prevent this, we [add a timeout callback](https://github.com/cure53/Flashbang/blob/master/shumway/examples/inspector/js/classes/FlashbangController.js#L88) after we load a flash file.
+ This process of creating iframes inspector is repeated until no new information is detected to build our parameters.