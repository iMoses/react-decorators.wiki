## Overview
This page provide a brief explanation of decorators in JavaScript and how to use them.

For more information on the subject try reading the following articles:
- [JavaScript Decorators: What They Are and When to Use Them](https://www.sitepoint.com/javascript-decorators-what-they-are/)
- [Exploring EcmaScript Decorators](https://medium.com/google-developers/exploring-es7-decorators-76ecb65fb841)
- [Decorators for JavaScript - TC39 Proposal](https://github.com/tc39/proposal-decorators)

### What is a Decorator?
> In object-oriented programming, the [decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern) is a design pattern that allows behavior to be added to an individual object, either statically or dynamically, without affecting the behavior of other objects from the same class. The decorator pattern is often useful for adhering to the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle), as it allows functionality to be divided between classes with unique areas of concern. The decorator pattern is structurally nearly identical to the chain of responsibility pattern, the difference being that in a chain of responsibility, exactly one of the classes handles the request, while for the decorator, all classes handle the request.
><br/>- Wikipedia

### Decorators Support in JavaScript
_Last updated: April 29th, 2018_

As of writing this article, decorators are still considered a draft (stage 2) and are not an official part of the language. In order to use the ES2015+ decorators syntax (`@decorator`) you'll need a JavaScript transpiler, such as [babel](https://babeljs.io/).

#### Babel Plugin
I assume that you have a babel setup, as it's outside the scope of this article.
Install [babel-plugin-transform-decorators-legacy](https://github.com/loganfsmyth/babel-plugin-transform-decorators-legacy/blob/master/README.md), if you haven't already, to enable the use of the decorator syntax.

```
@log({name: 'ajax', level: 'warn'})
class AjaxClient {
    @depracated
    registerHandler(name, handler) {
        // ...
    }
    // ...
}
```

#### Without Transpilers
Decorators are simply methods that take a function as an argument and return a modified, often wrapped version of it. Even without the decorator syntax you can still use the functionality provided by decorator functions.

```
log({name: 'ajax', level: 'warn'})(
    class AjaxClient {
        registerHandler = depracated(function(name, handler) {
            // ...
        });
        // ...
    }
);
```