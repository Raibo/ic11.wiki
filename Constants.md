Constants are declared outside of methods.  
Their values must be known at compile time (before the program runs)  
The compiler will simply substitute constants in code with their assigned values.  
Using constants allows to avoid unnecessary usage of registers, while also avoiding having nameless numbers all over the code.  

Syntax:
```
const TargetTemp1 = 297;
const TargetTemp2 = 297 + 3;
```
