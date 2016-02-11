Welcome to "duck-type". 

What is "duck type", or so-called 'duck typing'? The description displayed as below was referenced from [wikipedia](https://en.wikipedia.org/wiki/Duck_typing)

_The name of the concept refers to the **duck test**, attributed to James Whitcomb Riley, which may be phrased as follows:_

>When I see a bird that walks like a duck and swims like a duck and quacks like a duck, I call that bird a duck.

_In duck typing, a programmer is only concerned with ensuring that objects behave as demanded of them in a given context, rather than ensuring that they are of a specific class._

In Java world, duck typing was supported by interface, in JavaScript, duck typing was more nature. We needn't predefine **Class or Date Structure** before we use it. 'Object' is enough. Relative to Java, JavaScript is more easy to use. That is also why I like JavaScript.

But when program was grown up bigger and bigger, or I have to teamwork with other peoples sometimes, I began to miss **Type/Class**. 

For example, I don't know what parameter should pass to the function unless I have read full of the code. I mean,

```JavaScript
  function foo(config, in) {
    ...
    //How could y know what are "config" and "in"? 
    //especially more than 300 lines code write here?
    ...
  }
```
This could not be a problem in Java
```Java
  void funciton(Config config, InputStream in) {
    ...
    //We can know what is "config", and what is "in" clearly, 
    //there were Class before parameters.
    ...  
  }
```
  

