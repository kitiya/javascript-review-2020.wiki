## Introduction
* JavaScript was initially created as a browser-only language, but now it is used in many other environments as well.
* At this moment, JavaScript has a unique position as the most widely-adopted browser language with full integration with HTML/CSS.
* There are many languages that get “transpiled” to JavaScript and provide certain features. It is recommended to take a look at them, at least briefly, after mastering JavaScript.

## JavaScript engine
At present, JavaScript can execute not only in the browser, but also on the server, or actually on any device where there exists a special program called the JavaScript engine.

The browser has an embedded engine, sometimes it’s also called a “JavaScript virtual machine”.

Different engines have different “codenames”, for example:
* **V8** – in Chrome and Opera.
* **Gecko** – in Firefox.
* …There are other codenames like “**Trident**”, “**Chakra**” for different versions of IE, “**ChakraCore**” for Microsoft Edge, “**Nitro**” and “**SquirrelFish**” for Safari etc.

## The “script” tag
* We can use a `<script>` tag to add JavaScript code to the page.
* The `type` and `language` attributes are not required.
* A script in an external file can be inserted with `<script src="path/to/script.js"></script>`.

### External scripts
As a rule, only the simplest scripts are put into HTML. More complex ones reside in separate files.

The benefit of a separate file is that the browser will download it and then store in its cache.

After this, other pages that want the same script will take it from the cache instead of downloading it. So the file is actually downloaded only once.

That saves traffic and makes pages faster.