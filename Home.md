Ic11 is a high-level language that has a C-like syntax, tailored to Stationeers game ic10 "assembly" language.  
It's purpose is to simplify development of in-game scripts and also make more complex scripts possible.

The language support things like:
* basic branch and cycle instructions like if/then/else, for/while
* function calls and return values
* comments (single-line and multi-line)
* arrays
* device pin aliases
* referencing device pins by index (e.g. `var pressure = Pins[currentPinIdx].Pressure`)
* implicit string to hash code conversion (e.g. `var deviceHash = "StructureGasSensor"`)
* all ic10 math operations (such as `add`, `atan`, `xor`, etc.)
* batch operations (including slots)
* devices stack (based on pin or id)

Here is a little example of a ic11 program:
```
pin PA1 d0;
pin Valve1 d1;
pin PA2 d2;
pin Valve2 d3;

const TargetTemp1 = 297;
const TargetTemp2 = 297;

void Main()
{
    while(true)
    {
        yield;

        ControlTemp(0, 1, TargetTemp1);
        ControlTemp(2, 3, TargetTemp2);
    }
}

void ControlTemp(paIdx, valveIdx, targetTemp)
{
    var needCooling = Pins[paIdx].Temperature > targetTemp;
    var delta = Abs(targetTemp - Pins[paIdx].Temperature);
    var power = 10;

    if (delta > 5)
        power = 100;

    Pins[valveIdx].On = needCooling;
    Pins[valveIdx].Setting = power;
}
```

And here is the ic10 assembly generated for it:
```
alias PA1 d0
alias Valve1 d1
alias PA2 d2
alias Valve2 d3
beqz 1 15
yield
push 297
push 1
push 0
jal 16
push 297
push 3
push 2
jal 16
j 4
j 9999
pop r0
pop r1
pop r2
push ra
l r3 dr0 Temperature
sgt r3 r3 r2
l r4 dr0 Temperature
sub r0 r2 r4
abs r0 r0
move r2 10
sgt r0 r0 5
beqz r0 29
move r2 100
s dr1 On r3
s dr1 Setting r2
pop ra
j ra
```