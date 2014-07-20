#### Requirements :

* node.js version 0.8+ (http://nodejs.org/download/);

  ```
  sudo apt-get install nodejs
  ```

* grunt-cli (`npm install -g grunt-cli`)
* Java version 1.6+;
* and, of course, git.

#### Setup :

Now traverse into the **shumway** folder: `cd shumway`
And run `git init`

After that run `make bootstrap` inside that **shumway** folder to setup tools such as node.js libraries, SpiderMonkey JS shell, and Tamarin avmshell. That will also build playerglobal library.

#### Optional Requirements :

Additional utils might be needed (**not required at present**):
* For Tamarin's AVM2 tests:

  ```
  sudo apt-get install mercurial
  make -C utils/ install-tamarin-src install-tamarin-tests
  ```
* Flex SDK tools:

  ```
  make -C utils/ install-flex-sdk
  ```

