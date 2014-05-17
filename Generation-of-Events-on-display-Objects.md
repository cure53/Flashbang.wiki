The stage is available through [**swfController**](https://github.com/mozilla/shumway/blob/924fc360749d11f9a2b076953bc8b2f0fa27fca2/examples/inspector/js/inspector.js#L25) as [**swfController.stage**](https://github.com/mozilla/shumway/blob/924fc360749d11f9a2b076953bc8b2f0fa27fca2/examples/inspector/js/classes/SWFController.js#L103). Stage can be seen [here](https://github.com/mozilla/shumway/blob/master/src/flash/display/Stage.js).


##### How actually events work??

+ As everything is created on canvas, event listeners are [added to it](https://github.com/mozilla/shumway/blob/master/src/swf/embed.js#L78).
+ As it can be seen, **stage._mouseTarget** is updated as the mouse moves. So, when an **event** is caught, [corresponding actions](https://github.com/mozilla/shumway/blob/master/src/flash/display/Stage.js#L229) are taken depending if it a **simepleButton** or some other display object.


##### How to automate this??

**Method I**
+ Set **stage._mouseTarget** to our required display object.
+ Push mouse events into **stage._mouseEvents**.
+ Call **stage._handleMouseButtons** to trigger the handlers

**Method II**
+ Directly call the triggered methods for displayObjects, i.e if it is a button directly call **_gotoButtonState**.

**PS** : Either way care has to be taken to trigger events properly, i.e triggering a click will require two consequtive button states **over** & **down**.