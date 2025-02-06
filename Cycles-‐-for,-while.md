Cycles represent the need to repeat some code multiple times.  
How many times - depends on the cycle's conditions, and may not be even known in advance.  
In Stationeers, infinite cycles are quite popular, as most of the programs meant to run over and over indefinitely.  

You can use `break;` to exit a cycle immediately.  
Cycle can also prematurely end with `return` statement.  

## While
While is a more simple cycle type.  
It has a condition. In the beginning of each iteration, this condition is checked, and if true, the cycle continues.  

```
var a = 0;

// finite cycle, repeats 10 times
while(a < 10)
{
    a = a + 1;
}

// infinite cycle
while(true)
{
    Pump.On = Sensor.Pressure < 200;
    yield;
}

// break
while(true)
{
    break;  // exits the cycle even despite the condition is never false
}
```

## For
For cycle is a bit more complex than while, but not by a lot.  

It's header contains 1st statement, condition and 2nd statement.  
The 1st statement is executed once, before the cycle begins.  
The condition is checked before every iteration, and if true, the cycle continues.  
The 2nd statement is executed after every iteration.  

All of these - 1st statement, condition and 2nd statement may be omitted.  
In case of omitted statement, nothing gets executed.  
In case of omitted condition, the check always lets the cycle continue, as if the condition is literal `true`.  

Both statements can be any statement, not necessarily usual counter declaration and increment.  
The condition can also be any condition, not necessarily usual counter evaluation against an iteration limit.  

```
// finite cycle, repeats 10 times
for(var a = 0; a < 10; a = a + 1)
{
    yield;
}

// infinite cycle
for(;;)
{
    Pump.On = Sensor.Pressure < 200;
    yield;
}

// infinite cycle, but yield statement is in the header, yield is executed after every iteration
for(;;yield)
{
    Pump.On = Sensor.Pressure < 200;
}
```