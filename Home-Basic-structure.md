The overall ic11 program structure is the following:  
* pin aliases
* constants
* methods

Every program must have a `void Main()` method.  

Other additional methods may have return type either `void` or real and a desired amount of parameters.  
E.g. `void MyMethod1(temperature, pressure)`, `real MyMethod2(number)`  

Methods declaration order does not matter  

Program example:
```
pin Batt d0;
pin Gen d1;

const low 0.3;
const high 0.95;

void Main()
{
    while(true)
    {
        yield;
        
        if (Batt.Ratio < low)
            Gen.On = true;
        
        if (Batt.Ratio > high)
            Gen.On = false;
    }
}
```