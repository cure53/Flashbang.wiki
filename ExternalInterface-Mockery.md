Mockery to allow flash files make ExternalInterface calls when run in inspector. This mockery will also help in detection of calls to ExternalInterface directly (yay!).

+ The main module is defined [here](https://github.com/mozilla/shumway/blob/nat/src/flash.ts/external/ExternalInterface.ts).
+ A sample mock written for jwplayer is present [here](https://github.com/mozilla/shumway/blob/nat/examples/inspector/js/inspectorMocks.js).