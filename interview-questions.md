1.what is clearTimeout()?
2.what is useEffect(), useState?
3.what is useCallback(), useRef()?


Legato:
21/09/19

1. React reconciliation?
2. Control vs un control components.
3. Is Java script sync or async?
4. Java script is single thereaded language.
5. What is event loop?
6. what is diff call(), apply() and bind()?
   use call() or apply() when you want invoke function immediately, and modify the context.
   use bind() when you want that function to later be called with certain context, useful in events.
7. what is overloading?
  java script does not support overloading. if we will add function with same name different arguments, it consider last 
  define function.
8. what is overriding in js?
   https://javascript.info/class-inheritance

9. <script type='module' src=''>---- modern J's

<script noModule src='' > ---- legecy js

10. What Incremental Dom

11. What Call back function how to add script tag dynamically? 

https://javascript.info/callbacks









Saipaint


1. Flex box vs grid?
Flex box is one dimensional, flex is best for arranging elements in either a single row or single column.

grid is two dimensional.grid is best for arranging elements in multiple rows and columns.
2. What is box model?
3. What is box-sizing border-box?
4. Shallow copy vs deep copy?
Shallow copy that reference value to Target object.
Deep copy: the copy and the original object will not share anything.


8/8/19
Cybage
1. (function() {
  a = 10;
})();
console.log(a)

2. var myString = "HELLO"; 
 function char_count(str, letter) 
{
 var letter_Count = 0;
 for (var position = 0; position < str.length; position++) 
 {
    if (str.charAt(position) == letter) 
      {
      letter_Count += 1;
      }
  }
  return letter_Count;
}

console.log(char_count('w3resource.com', 'o'));

3. forRoot() vs forChild()?
  @NgModule({
   imports: [RouterModule.forRoot(ROUTES)]
  })
  ForRoot:- When registered at the root, the module should be used as follows.
  ForChild: For submodules and lazy loaded submodules the module should be used as follows.

4. typeof null and typeod NaN
5. ng build --prod?
  (it will aot build) and ng build --dev (it will run JIT).
6. what are environment in angular? 

7. what does angular json?

8. what is provider in react js?
   provider makes the redux store available to any nested component that have been wrapped the connect() function.
9. what are parameter pass in create store?
  createStore(reducer, preloadstate, enhancer); 
  const rootReducer = combineReducers({
    burgerBuilder: burgerBuilderReducer,
    order: orderReducer
   });
   const store = createStore(rootReducer,  composeEnhancers(applyMiddleware(thunk, sagaMiddleware)));

  https://redux.js.org/api/createstore

10. where will store token in react js?

11. what diff b/w 10px vs 10VH? (px = pixel absolute length units are fixed. )
   * Pixels (px) are relative to the viewing device
   * Relative to 1% of the height of the viewport*

11. what is view port?








20/5/19
Wells Fargo
1. What if with out DOCTYPE.
2. Display none and visibility hidden.
3. What is component?
4. How to create custom pipe.
5. What is template?

Component controls a patch of screen called a view.

Template is form of HTML that tells angular how to render the component.


**19/5/19**
1. tell me about your self?
2. what current project and your responsibilities?
3. what is challenge in your current project?
4. what is web pack?
5. what are loaders (babel_loader, css_loader) and plugins(uglify) in webpack?
6. what is babel?
7. how to start react? (npm start).
8. how to avoid security vulnerable?
9. DOM-based cross-site scripting (XSS)?
[Owasp](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.md)
10. Open Web Application Security Project (OWASP)?
11. How to Avoid Cross-site scripting Vulnerabilities?
12. Enterprise Security API(OWASP ESAPI)?

//
challenge
when the pop up opwn, we click tab  the focus should not move out pop up window. as per accessibility stands it render only that popup. i fixed by using custom directive.

what is web pack?

((app.js)-entry) -------(Loders (eg:bablel-loader, css loader))----------(Plugin(eg.uglify ))------->(Output(eg: dist/bundle.js))

Webpack: - webpack is bundler but it actually is more than that, a bundler alone would just concatenate files, but it also allows you to optimize your files and you hook in  various plugin so called loaders to also transform  your file.


 
**8/5/19**
**verizon**
1. what are Es6 features?
   const, let , spread, rest, destructuring, arrow functions
2. where do we use arrow function and purpose?
3. promise.all([])?
4. import and export?
5. how to make ajax call to sync call?
  async: false
6. what is promise?
 .catch()
 .done( null, handleErrors );
 // if `handleErrors(..)` caused its own exception, it would
 // be thrown globally here
 // Promise.all waits until all jobs are resolved

7. 

Factset
1.diff == and ===? and example.

2. Window.alert,prompt, confirm loaction, document?

3. Diff var vs let?

 Var function scope. Let and const is block scope. If don,t use var this variable assigned to global scope.
4. Local scope is more important.




 
**20/3/19**
**E-PAM**
1. what diff forech and map?
2. what is event life cyle?
3. deep copy vs shollow copy?
  ` var newObj = JSON.parse(JSON.stringfy(obj))`
4. How to object is readonly? `Object.freeze();`
5. what are object methods?
6. what are array methods?
7. what is HOC? (High order component)
8. what is ref?
9. what is context?
10. what is fragment?
11. what is prop-types?
12. How merges array?
  [1,2].concat([2,10])




16/03/19
**Berkedia**
1. what do you know React JS?
2. how to pass parent to child prop? (props: pass data from parent component).
3. what is diff state vs props?
4. what is promise ? how to execute promise?
5. which component life cycle when props changed?
6. what is component life cycle?
7. what does the state?
8. tell me about redux?
9. what is store?
10. what is action?
11. how action trigger?
12. what async and sync?
13. what is call back function vs promise?




23/4/2019

1.diff splice vs slice?

splice the original array is affected.

Slice the original array is not affected.
`//splice`
`var array=[1,2,3,4,5];`
`console.log(array.splice(2));`

`//slice`
`var array2=[1,2,3,4,5]`
`console.log(array2.slice(2));`


`console.log("----after-----");`
`console.log(array);`
`console.log(array2);`


1.What is ‘this’. What is the output if we print ‘this’.1.Css style proirity  - inline,class, id?

2.what is meta viewport in html and why we are using?

3.what ajax?

4.what are the response will get in ajax from server?

5.what is <!doctype> ? is that mandatory to give it in the top of the document?
6.what is json?
7.what is scope?
8.call and apply()?
9.default base object?
10.what are the new api's available in HTML5?
11.box model in css?
12.typof JSON data?
13.while giving multiple events to a single element what will happen?
14.what is advantage of Angular JS over Jquery?
15.different b/w javascript object and json object?
16.what is the protocol used to make ajax request?
17.what are the ajax states?
18.css browser compatibility for boxmodel?
19.what is the object used for making ajax request?
20.inline and block level elements?
21.diff b/w paragraph and div?
22.how to acheive inheritance?
23.primitive data types?

24.`function myfunc()`
    `{`

       `return "hello";`

    `}`

   `console.log(myfunc().length);`

and 

`function myfunc(a,b)`
    `{`

       `return a+b;`

    `}`

   `console.log(myfunc(5,5).length)`

25.have you received "Null" any where while working in javascript. Explain any one of the scenario?
26.how to find length of object?
27.what are the tools you will use to validate these files? (.html,.css,.js)
`28.var x=10;`
   `function()`
	`{`
		`alert(x);`
		`x=20;`
		`alert(x);`
	`}`
`29.var x=10; `
`var y;`

`alert(x);`

`alert(y);`

`alert(z);`
30.what are the new elements added in HTML5?
31.how many ways add event to an element?
32.how many ways to create object?
33.prototype?
34.operator available in js?

2.	What is event bubbling and capturing?
3.	How to add events to the element?
4.	How to improve performance of application?
5.	What is event delegation?
6.	What is variable hoisting?
7.	How can we get tag name when event bubbles?
8.	How to print all the data of object?
9.	Difference between == and ===.
10.	Output of null == undefined and null === undefined.
11.	Type of null and undefined.
12.	Different way to declare function.
13.	Different way to create object.
14.	Different way to access keys of object.
15.	How to know if particular key is exist in the object or not?
16.	Explain the features of OOPS in JavaScript.
17.	How can we implement inheritance in JavaScript?
18.	How can we implement abstraction in JavaScript?
19.	What is prototype?
20.	Write a code to get unique numbers from the given array without using loop. [1, 1, 2, 3, 4, 4, 4, 5]

`function onlyUnique(value, index, self) { `
    `return self.indexOf(value) === index;`
`}`

`// usage example:`
`var a = ['a', 1, 'a', 2, '1'];`
`var unique = a.filter( onlyUnique ); // returns ['a', 1, 2, '1']`

21.	What is closure? Write a code to demonstrate it.
22.	Explain few CSS3 properties.
23.	Explain positions in CSS.
24.	How to create pop up box with other elements inactive?
25.	What are the states in Ajax?
26.	What is type conversion?
27.	Data types in JavaScript.
28.	Type of Function and Array.
29.	How to ensure that we don’t have logical error in the script?
30.	What is HTML DOCTYPE?
31.	How can we access the all the ‘li’ elements of ‘ul’ by using JavaScript?


1. event elevation
2. css positions
3. difference between == and ===
4. boolean values for null == undefined , null === undefined 
5. json dot notations
6. find a particular key in json object
7. how to access json key name with space like (roll number as a key name) 
8. how to access li elements in ul tag using javascript
9. mvc pattern
10.where we will write ajax call in mvc pattern
11.anoynomous function
12.data types in javascript
13.type of null
14.difference between null and undefined
15.how we will improve performance in web applications
16.where we will write our script and link tags in html page and in order to improve performance where these tags will write
17.variable hoisting
18.break points in media queries for responsive design
19.how many ways to define our functions in javascript and what are they?



1. what is jquery.min version used for? why should we use?
2. what is isNaN()?
3. what is type conversion?
4. what is self invoking function?
5. grid system in bootstrap?
6. inheritance in javascript?
7. what format we get the java response if we send ajax request.
8. Json object notation.
9. types of popup boxes.
10. what is CDN? pros and cons?, what type od cdn's you have used?
11. how the ajax request is sent? 
12. jquery onload function ?
13. what is jquery chaining?
14. can we convert a number to string?
15. roles and responsiblities in your last project?

 

1. var x=10
   var y
   alert(x);
   alert(y);
   alert(z);

2. In anchor tag what does href do?

3. To stop the default action of above html what we should use in javascript?

4. What is Event Capturing & Event bubbling?

5. To stop the Event bubbling, what event need to use?

6. Scenario:  Ui have id & under which few li tags are present.How to call all li tag in javascript?

7. var x=10;
   alert(x);
   x=20;
   alert(20);

8. function(x,y){
	return (x+y)
   }
  How this function works?

9. alert(x);
   alert('Hello World');
   What will be the output?

10. how to find the length of String, array?

11. What is default object?

12. What is Ajax? 

13. What XMLHttpRequest do & the purpose of use?

14. Ajax browser compatibility how to check?

15. What is JSON & Why Notation is added in JSON?

16. What is the difference between jacascript object & JSON object.

17. To get the other object properties, What concept you should use?

18. Types of function?

19. Call & Apply method

20. What is window?
 
21. What is document in "document.getElementById" ?

Java script interview questions.

1.closure with example.

2.how do you achieve inheritance using oojs

3.hoisting

4.var a=10;

function aa(){
Console.log(a);
a=20;
console.log(a);


}

aa();

5.how do you create namespace in javascript.

6.create namespace in javascript.

7.ajax states.

8.which type of date can we expect in ajax response?

9.default object in browser?

10.difference between call and apply

11.difference between on and live in jquery?

12.different ways of creating objects in javascript?

13,difference between json and javascript object? 

![](https://github.com/niruyadav200/angular/blob/master/IMG_20190218_164029.jpg)

![](https://github.com/niruyadav200/angular/blob/master/IMG_20190218_164039.jpg)

![](https://github.com/niruyadav200/angular/blob/master/IMG_20190218_164046.jpg)
