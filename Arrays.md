Arrays index starts from 0.  
There are 2 ways to declare an array.  
```
// by size
var array1 = [5];

// by enumerating elements
var array2 = { 1, 2, 3, 4, 5 }
```
Any number in this example may be a variable, a constant or an expression.  

Declaration by size will NOT clear the stack across the reserved range.  
So, if there were some values in these stack cells, they will persist in the array elements.  

Declaration by enumeration will put the enumerated values into the stack one by one.  

You can access the values in the array like so:
```
array2[0] = 6;
array2[1] = 9;
var value = array2[3];
```

A variable that stores the array is actually storing a number that points to Stack where the array begins.  
So you can pass these as parameters and return from methods.  

You can even put a Stack address into a variable and access it as if it was an array, and it will access Stack by this address plus index.  
Though, if there was no array declaration, the stack range will now be reserved, and may be used by a method call or another array declaration.  