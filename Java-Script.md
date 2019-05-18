**Array.concat()**: method is used to join two or more arrays.
This method does not change the existing arrays, but returns a new array, containing the values of the joined arrays.

var arr1 = ['test1', 'test2'];
var arr2 = ['test3', 'test4'];


Object.assign

Slice

Splice

Map


Gang of design pattern
Secrect of java script ninja
Foundation of webdesign by Thomas michaud

Render engine = HTML + CSS
Google chrome v8 engine
Firefox spidrer monkey engine

JIT just in time compiler.

Bind : For given function, creates a bound function that has the same body as the original function. In the bound function, the this object reslove to the passed in object. The bound function has the specified initial parameters.

Bind() return a new function that is hard-coded to call the orignal with this  context set as you specified.

Call(): we need to pass it a context. We can do that call.

 
[1,2,3].forEach(function(){},obj);
This:
This is actually a binding that made when function is invoked. And what it reference is determined entirely by the call site where function called.

The context is the object that call the function.

If strict mode is in effect the global obect not eligible for defalut binding, so this is instead set to undifined.

Reserved kywords are not allowed. In strict mode.

Debugger; for pause in developer tool
"use strict"; the global object is not eligible for default binding.

Binding:
Default Binding 
Implicit Binding
Explicit Binding
New binding


Arrow function expression has shorter syntax than a function expression and does not have it own this , argument, super, or new.target.  and lexically binds it this value.

Arrow function are best for call back or method like map, reduce, or for each.

Function declaration: 
Function declaration Load before any code Is executed .
Function expression:
Function expression load only when interpreter reaches that line of code. 

Primitive data types:
Number
String
Boolean
Undefined
Null

Six falsy vlaues:
"", null, undefined, 0, NaN, false

Typeof operator returns a string that represents the data type.

Calls a method of an object, substituting another object for the current object.

Call and apply methods 

Since the new was not used the instance is undefined.

The super power of constructors
A new empty object is created.
Returns its own alternate object

Function as a constructor new 
Invocation function
Function()
new function()
F.Call() and f.apply()

Anonymous function used in cases we wish create function for later use.
Ex: As a timeout or event handler

Window.onload  = function(){}
setTimeout(function(){},1000)

Window Load : it will execute fully loaded images and html.
Document.readystate : it will execute when dom fully loaded.

Recursion: Whenever a function calls it self

Call and apply allows us to borrow functions and set this value in function invocation.
In addtion the apply finction in paticular allows us to exucute a function with an array of parameters


Global variable should be avoided in order to lower the possibility of variable naming collisions. The idea is simple you create only one global object and all other variable and functions become properties of that object.

Promise: Promise are an alternative  callback for delivering the result of an asynchronous computation.

Closures: Closure is function having access to the parent scope even the function has closed.

The closure is a collection of all the variables in scope at the time of creation of the function.

From <https://medium.com/dailyjs/i-never-understood-javascript-closures-9663703368e8> 


Closure are frequently used for callbacks.
Also frequently when attaching event listener.
Private propties using closures

Closure is when a function able to remember and access its lexical scope even that function is executing ouside its lexical scope.

Prototype: Every java script has prototype the prototype is also on object. All java script objects inherit their properties and methods from their prototype. 
Prototype propery are shared objects.
When function is invoked using the new operator an object is created and returned.
Moving shared properties to the prototype.
To save lot of memory to using prototype.
Where propties don't change across instance

Child.prototype = new parent();
Child.prototype.constructor = child;

You should consider adding the resuable properties and methods to prototype.

When child modifies the prototype, the parent get changes.

Call back

When ever we setup a function to be called at a later time

**Destructuring**: Destructuring is a convenient way of extracting multiple values from data stored in objects and arrays.

**Pseudo class**: Is a key word added to a selector that specifies a special state of the selected element. For example :hover can be used to change a button color when the user hover over it.

**Event propagation:**
1. Capturing phase: The event goes down to element.
2. Target phase: The event reached the target element.
3. bubbling phase: The event bubbling up from the element.
4. Event.Stoppropagation: Prevent further propagation of the current event in capturing and bubbling phase.
5. Event. PreventDefault: To stop default action of an element.
6. cancelBubble(): method prevents the event-flow from bubbling up to parent elements.
7. stopImmediatePropagation(): method prevents other listeners of the same event from being called.
**Tip:** To prevent both bubbling up to parent elements and capturing down to child elements, use the stopPropagation() method instead.

`function func1(event) {`
  `alert("DIV 1");`
  `event.cancelBubble = true;`
`}`
Proxy: Proxy object is used to define custom behavior for fundamental operation (eg property lookup, assignment, enumeration, function invocation)
P = new Proxy(target, handler);

Split: Split a string into an array of sub string

Reverse(): Reverse the order of the elements in an array.

localStorage property allows you to access a storage object for the document.

Local storage: Local storage has no expiration set

Session storage gets cleared when page ends.

Webpack is a module bundler. It main purpose is to bundle JavaScript files for usage in a browser

The anonymous wrapper function are also useful for wrapping libiraries.

Function properties
Function.lengtth
Function.prototype
Function.name
Function.arguments
Function.prototype.constructor
Methods
Function.prototype.apply()
Function.prototype.bind()
Function.prototype.call()
Function.prototype.toString()

Revese string:
String.prototype.revesr = function() {
return Array.prototype.revese.apply(this.split('')).join('');}

Hoisting

Hoisting is JavaScript default behavior of moving declaration to the top of the current scope

Local Storage:
Stores data with no expiration date, and get cleared only through java script or clearing the browser cache / locally stired data

Session Storage:
The sessionStorage object stores data only for a session, meaning that the data is stored until the browser is closed.( tab)
. Data is never transferred to the server.

Cookie:
 store data that has to be sent back to server with subsequent requests. It expiration varies based on the type and expiration duration can be set from either server-side or client-side.

. Cookies are primarily for server-side reading ( can be also be on client side) localstorage and session storage can only be read on client side.
. Cookies can be made secure by setting the httpOnly flag as true for that cookie. This prevent client side acess to that cookie 

Spread syntax
Allows an iterable such an array expression and string to be expanded in places where zero or more arguments or elements are expected.
Or 
An object expression to be expanded in place where zero or more key value pair ( for object literal ) are expected.

Rest of arguments in to array.

Style:
<link rel ="" href = " ">
Meta data:
Author
Description
Keywords 

Repsonsive

< meta name = " viewport "
Content= " width= device-width , initial-scale= 1.0"  >
@media screen and ( ) {
  }
Boot strap

.load() method loads data from server and puts the retuned data into the selected element.

Duplicate array

Var arr = [9,9,2,3,4,5,4 ];
 var sort_arr  = arr.slice().sort();

If( arr[ i+ 1] == arr[i ] ) 

Array Methods
Slice method slices out a piece of an array into a new array.( shallow copy )

arr.slice()
Splice() method changes the contents of array by removing existing element and or adding new element.

Synchronous operation blocks a process till operation completes.

Asynchronous operation is non blocking and only initiates the operation.

Event delegation: It allows us to add an event listener to one parent, and avoid to add many event listeners to specific nodes.

From <https://medium.com/@florenceliang/javascript-event-delegation-and-event-target-vs-event-currenttarget-c9680c3a46d1> 


Call By Value :- when an argument is pass by value, the data item is copied to the function.
Call by reference :- when an argument is pass by reference, the address of a data item is passes to the function.

**Object.freeze()** : method freezes an object. A frozen object can no longer be changed; freezing an object prevents new properties from being added to it, existing properties from being removed, prevents changing the enumerability, configurability, or writability of existing properties, and prevents the values of existing properties from being changed. 

`const object1 = {`
  `property1: 42`
`};`

`const object2 = Object.freeze(object1);`

`object2.property1 = 33;`
`// Throws an error in strict mode`

`console.log(object2.property1);`
`// expected output: 42`

**Cross-Origin Resource Sharing (CORS)**:

XMLHttpRequest and the Fetch API follow the same-origin policy.

**instanceof** allows to check if the object created by given constructor.

**[Callback](https://www.academind.com/learn/javascript/callbacks-vs-promises-vs-rxjs-vs-async-awaits/)**



he reason why it doesn’t work is that JavaScript code runs in a non-blocking way. That means, that it won’t wait for async code to execute and return a value - it will only execute line for line until it’s done. 

`const getUser = () => {`
  `setTimeout(() => {`
    `return { name: 'Max' }`
  `}, 2000)`
`}`

`const user = getUser() // This doesn't actually fetch the user`
`console.log(user.name) // This won't work`


`const getUser = cb => {`
  `setTimeout(() => {`
    `cb({ name: 'Max' })`
  `}, 2000)`
`}`

`getUser(user => {`
  `console.log(user.name) // Prints 'Max' after 2 seconds`
`})`

`Callback Hell`

It could quickly grow to use multiple callbacks and nesting them into each other won’t make your code easier to read, understand or maintain.

Callbacks are okay for single asynchronous operations.

but multiple call backs and nesting go with promise.

**Promise**:
When calling resolve(data), you resolve (= complete) the promise and return data to the function executed in the then block.

You could also call reject(err) to throw an error. I’ll come back to error handling later.

`const getUser = () => {`
  `return new Promise(resolve => {`
    `setTimeout(() => {`
      `resolve({ name: 'Max' })`
    `}, 2000)`
  `})`
`}`
`getUser().then(user => {`
  `console.log(user.name)`
`}) `