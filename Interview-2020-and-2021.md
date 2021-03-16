Date 15/3/2021
Synichron
1. what is mixin?
A Mixin is a block of code that lets us group CSS declarations we may reuse throughout our site.

To define mixin:

@mixin grid($flex: true /*default argument*/) {
    @if $flex {
        @include flex;
    } @else {
        display: block;
    }
}
To use a Mixin, we simply use @include followed by the name of the Mixin and a semi-colon.

/*scss*/
.row {
    @include grid(true);
}

https://www.toptal.com/javascript/interview-questions

2. 

Date 26/02/2020
State street and capgemani
1. what is chaining in js?
answer:
https://www.youtube.com/watch?v=gHTUtEZVIzE&ab_channel=SteveGriffith
https://medium.com/backticks-tildes/understanding-method-chaining-in-javascript-647a9004bd4f
2. add(2)(3)(5) and currying?
answer:
https://theanubhav.com/2019/02/03/js-currying-in-interview/

3. what redux-thunk and saga?
https://www.youtube.com/watch?v=aNzxPSPpGeI&ab_channel=Codewithtkssharma
https://medium.com/@shoshanarosenfield/redux-thunk-vs-redux-saga-93fe82878b2d

4. var a = 1; console.log(a, a); var a; let a=10;






Date 23 october 2020
1. var a={}, b={key:'b'}, c={key:'c'}; a[b]=123; a[c]=456; console.log(a[b]);
2. [7,"a","b",5, 0.1, "c", 0.5, 9, 1]
3. what is websocket?
4. change detection starge
5. what are css position?
6. how diff html4 and html5?
7. what purpose semantic elements?
8. what is doctype?

-https://www.bitdegree.org/learn/doctype-html
> <!Doctype html>
> <!Doctype html 4.0>

- HTML5 semantic elements also help search engines to read the page and find the required information faster.