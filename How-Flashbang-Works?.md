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

The whole data of flashVars and their sinks is used to determine the type of payloads that can be used for testing