Variables represent stored values in code.  
In ic10 a register can only ever store a real number (a number with decimal point), therefore in ic11 this is the same.  
Ic11 supports arrays, and an array reference can be stored in a variable, but the value is still a number - the stack address of the array 0's element.  

Syntax:
```
var pressure = Base.Pressure;  // Base is accessing the base device, which is db
var morePressure = pressure + 50;
```
