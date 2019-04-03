Const a = [1,2,3 ]
 is block scoped delcaration.
 the a vaiable does not hold a const array; rather it holds a constant to the array. The array it self is freely mutable.


Spread or rest operator:
Spread - used to split up array element or object properties.
	Const newArray = […oldArray, 1,2];
	Const newObhect = {…oldObjec, newProp:5};
... Operator that's typically referee to spread or rest operator.
	
Function foo(. X, y, z ) {.
 console.log
 }
foo( ... [1,2,3 ] )// spread 
foo ( 1,2,3,4 )

... Is used in front of array ( actully it itreable ) it act to spead it out into individual vlaues.

Rest - used to merge a list of function of argument in to array.
 	Function sortAgrs(…args) {
	        Return args.sort()
	} 
Gather the rest of argument into array

Default praemeter vlaues

Destructuring assigment
Syantax is a java script experession that makes it possiable to un pack values from array or properties from 
Objects, in to distinct variables.
 
[ a, b ] = [ 10, 20]

( { a, b } = { a : 10, b: 20 } )
