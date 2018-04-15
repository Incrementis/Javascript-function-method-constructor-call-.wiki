# Welcome to the Javascript-function-method-constructor-call- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-function-eval-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-a-little-bit-about-this-/wiki)
***

Functions, methods and constructors are in Javascript different variations of one common thing and that is **function**.
These three function patterns can be called in a visible distinct way:  

***

1. #### Function call - example
***

```javascript
function simpleFunction()
{
    alert("Hello world");
}

//Call
simpleFunction();
```

***

2. #### Method call - example
***

```javascript
var simpleObject = 
{
   method: function()
   {
       alert("Hello world");
   }
}

//Call
simpleObject.method();
```

***

3. #### Constructor call - example
***

```javascript
function simpleConstructor(anyArgument) 
{
   this.attribute = anyArgument;
}

//Using the 'new' operator treats it as a constructor
var anyObject = new simpleConstructor("Hello world");

//Call
simpleObject.attribute();
```


## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-function-method-constructor-call-/blob/master/wiki_images/Figure1.jpg)

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
