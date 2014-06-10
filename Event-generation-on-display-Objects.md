The stage is available through [**swfController**](https://github.com/mozilla/shumway/blob/924fc360749d11f9a2b076953bc8b2f0fa27fca2/examples/inspector/js/inspector.js#L25) as [**swfController.stage**](https://github.com/mozilla/shumway/blob/924fc360749d11f9a2b076953bc8b2f0fa27fca2/examples/inspector/js/classes/SWFController.js#L103). Stage can be seen [here](https://github.com/mozilla/shumway/blob/master/src/flash/display/Stage.js).


##### How actually events work??

+ As everything is created on canvas, event listeners are [added to it](https://github.com/mozilla/shumway/blob/master/src/swf/embed.js#L78).
+ As it can be seen, **stage._mouseTarget** is updated as the mouse moves. So, when an **event** is caught, [corresponding actions](https://github.com/mozilla/shumway/blob/master/src/flash/display/Stage.js#L229) are taken depending if it a **simepleButton** or some other display object.


##### How to automate this??

_Method I_
+ Set **stage._mouseTarget** to our required display object.
+ Push mouse events into **stage._mouseEvents**.
+ Call **stage._handleMouseButtons** to trigger the handlers

_Method II [Under Use]_
+ Directly call the triggered methods for displayObjects, i.e if it is a button directly call **_gotoButtonState**.

**Known Issues :(**
+ Some flash files have initialization animations, all the actions have to be done after this period. There is no solid way to determine this, so proposed method is to let the swf play for variable amount of frames (achieved from **swfController.play**)
+ Inability to reload a flash file in inspector in current Shumway version.

**Commit** : https://github.com/cure53/Flashbang/commit/63c2b63a99dce80e4d20472daa2d21f0b56b5b0c