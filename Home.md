#### How to use Flashbang?
+ Clone the repo.

```
git clone --recursive https://github.com/mozilla/shumway
```

+ Environment has to be prepared once. Check [this](https://github.com/cure53/Flashbang/wiki/Environment-Setup).
+ Run a web server from the root directory. Just run the following command if you have python

```
python2 -m SimpleHTTPServer
```

+ Visit **/shumway/examples/inspector/inspector.html** to run a swf only once. Console to logging is enabled by default. So keep developer tools open.
+ To try fuzzing a swf visit **/src/flashbang.html** and open an swf. Keep developer tools open
+ Select a file and perform the required actions. FlashVar names will be logged to console
