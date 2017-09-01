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

## Code structure
### Statements
Statements are syntax constructs and commands that perform actions.

## use strict
For a long time JavaScript was evolving without compatibility issues. New features were added to the language, but the old functionality did not change.

That had the benefit of never breaking existing code. But the downside was that any mistake or an imperfect decision made by JavaScript creators got stuck in the language forever.

It had been so until 2009 when ECMAScript 5 (ES5) appeared. It added new features to the language and modified some of the existing ones. To keep the old code working, most modifications are off by default. One needs to enable them explicitly with a special directive `"use strict"`.

### Ensure that “use strict” is at the top
Please make sure that `"use strict"` is on the top of the script, otherwise the strict mode may not be enabled.

Only comments may appear above `"use strict"`.

### Always “use strict”

The differences of "use strict" versus the “default” mode are still to be covered.

At this point in time it’s enough to know about it in general:

1. The "use strict" directive switches the engine to the “modern” mode, changing the behavior of some built-in features. We’ll see the details as we study.
1. The strict mode is enabled by "use strict" at the top. Also there are several language features like “classes” and “modules” that enable strict mode automatically.
1. The strict mode is supported by all modern browsers.
1. It’s always recommended to start scripts with "use strict". 