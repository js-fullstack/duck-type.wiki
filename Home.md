Welcome to "duck-type". 

What is "***duck type***", or what is so-called "*duck typing*"? The description of the term displayed as below was referenced from [wikipedia](https://en.wikipedia.org/wiki/Duck_typing).

_The name of the concept refers to the **duck test**, attributed to James Whitcomb Riley, which may be phrased as follows:_

>When I see a bird that walks like a duck and swims like a duck and quacks like a duck, I call that bird a duck.

_In duck typing, a programmer is only concerned with ensuring that objects behave as demanded of them in a given context, rather than ensuring that they are of a specific class._

In Java world, duck typing was supported by interface, in JavaScript, duck typing was more nature. We needn't predefine **Class or Date Structure** before we use it. "Object" is enough. Relative to Java, JavaScript is more easy to build up program. That is also one reason of why I like JavaScript.

But when program was growing up bigger and bigger, or I have to teamwork with other peoples, I found I began to miss **Type/Class** more and more.

For example, when I try to reuse a function, but I don't know what parameter should pass to the function unless I have read full of the code. I mean,

```JavaScript
  function foo(config, in) {
    ...
    // How could y know what are "config" and "in"?
    // Especially more than 300 lines code and a few comments write here.
    ...
  }
```
This could not be a problem in Java
```Java
  void function foo(Config config, InputStream in) {
    ...
    // We can know what is "config", and what is "in" clearly, 
    // even before reading any code of implements, 
    // because there were Class Name before each of parameters.
    ...  
  }
```

Another Example:
The function named 'foo' have worked correctly for long time, but  recently, it dose not work **sometimes**, more strange is 'Unit Test' was passed. What happened? Who changed code??!! 
```JavaScript
  function foo(config, in) {
    ...
    // We have to debug the code line by line, if error stack was hard to understand. 
    ...
  }
```
UT was passed, that means UT might is not enough **OR** error was caused by parameters changed by some of callers. But what if there are hundreds call on the function? Maybe, at last,  we found the error was imported by a **refactor** a week ago, we have removed a property of parameter "config" at that time.

"Build up easily, but maintain hardly" is impression of JavaScript for many peoples.  

The languages like Java/C/C++ are better to solve the issues like above. Compiler protect us to avoid many error by **Type/Class Predefine**. but we also pay lot of cost for it meanwhile. We have to predefine everything, even we only use an object internally or temporarily.

We are not intend to talk about which language is better. The only thing we want to do is try to avoid the drawback cause by missing type define in JavaScript.

duck-type is JavaScript library, it try to **alleviate** the pain like above by importing "Type Checking" into JavaScript, exactly to say ["Duck Typing Test"](https://en.wikipedia.org/wiki/Duck_typing). In fact, the library is one implementation of ["Interface Pattern"]

  