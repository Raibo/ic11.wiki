## Basic concept
In programming, "logic" usually means boolean values `true` and `false`, their usage and interactions.  

For example, it is `true` that `10` is greater than `5`.  
If something is not `true`, then it must be `false`, and vice versa.  

Usually, in programming, there is a boolean data type that allows to create variables that can hold either `true` or `false`.  
Stationeers' ic10 language, however, does not have any data types other than numerical.  
Therefore, `0` is treated as `false`, and everything else is treated as `true`.  

Ic11 language, however, still offers `true` and `false` keywords, which get interpreted as `1` and `0` respectively.  

Logic values are widely used in Stationeers' devices. The most ubiquitous value is `On`.  
If it holds `0`, then the device is turned off, and if it holds anything but `0`, the device is turned on.  
This means that you can turn devices on and off by simply writing values into their `On` Logic parameter.  

## If-statement
Another use of logic values is so-called "branching", which means, if given `true`, the program will continue in one way, and if given `false`, in the other way.  

The most ordinary way to allow a program to run differently based on a boolean value is if-statement.  
Here is a simple example of this.  
```
var isOverpressured = GasSensor.Pressure > 40000;

if (isOverpressured)
{
    FlashingLight.On = true;
    ExhaustPump.On = true;
}
else
{
    FlashingLight.On = false;
    ExhaustPump.On = false;
}
```
In this example, we read pressure from a sensor, and if it exceeds 40000, `isOverpressured` variable will hold `true`.  
Then we pass this variable over to the if-statement. It will execute the 1st block if the value is true, and the 2nd block otherwise.  

You can also put the comparison directly into if-statement  
```
if (GasSensor.Pressure > 40000)
{
    ...
}
```

Note, that in this simple example the if-statement is not mandatory to achieve the same result.  
We can avoid using it by directly writing `isOverpressured` value to the devices.  
```
var isOverpressured = GasSensor.Pressure > 40000;

FlashingLight.On = isOverpressured;
ExhaustPump.On = isOverpressured;
```

However, this doesn't mean that the if-statement is useless. As your programs will grow more complex, you will find using it inevitable.  

Also, the `else` part can be omitted, if you don't have anything to do in case of a `false` value.  

The braces can also be omitted, if the block only contains just one statement.  
Keep in mind that if there is `else` part, you can only either use braces for both blocks or omit braces for both blocks.  
You cannot have `if` part with braces and `else` part without, even if the `else` part only contains one statement.  

## Comparisons and operators
There are great many things that return boolean value when used.  
The most obvious ones are comparisons.  
In your programs, you can check if some values are equal, one or the other is greater or less, and so on.  
The result of such and similar operations is always a boolean value.  
When you say `a > b`, it may only be either `true` or `false`.  

Common comparison operators:
`>, >=, <, <=, ==, !=`

There are more, like "approximately equal", but if you need this, you probably already know what you are doing.  

## Combining logic and Truth table
You can combine boolean values in some ways.  
The obvious examples are AND, OR operators.  
This is needed when you check for multiple things to be `true` or `false` and need to act based on that.  

For example, `10 > 5` AND `4 < 8` is `true`. Because both of them are `true`.  
If one of the two would be false, the whole sentence would be also `false`, because AND means that both should be `true`. 

To illustrate this, people use Truth tables. They show how a logic operator behaves given different inputs.  

AND  
A | B | A AND B
--- | --- | --- 
false | false | false
false | true | false
true | false | false
true | true | true

OR  
A | B | A OR B
--- | --- | --- 
false | false | false
false | true | true
true | false | true
true | true | true

## AND and OR operators in ic10 and ic11
ic10, while somewhat acknowledging truthful and falseful numbers, does not provide boolean operators strictly for combining them.  
It only provides bitwise operators, which take a number, look at how the number is stored in memory, take the sequences bits and do the operation for each pair of those bits, one bit from A against one bit from B, one by one, until all bits are done.  
The operation then returns a number that is represented by the resulting sequence of bits.  

We don't care much though, because it so just happens that those bitwise operators give the same results as long as you provide "zero" and "non-zero" values as `false` and `true` respectively.  

The only exception is NOT operator.  
Bitwise NOT will not make a value of `1` into `0` when applied to it.  
Therefore, ic11 make the distinction between logic and bitwise NOT operator, using "equals zero" operator for logic NOT.  
Ic11 does not make such distinction for the rest of the logic operators.  

Syntax:
```
var areBothTrue = a & b;  // AND
var atLeastOneTrue = a | b;  // OR
var oppositeOfA = !a;  // Logic NOT

var bitwiseNotOfNumber = ~a;  // Bitwise NOT, does not align with boolean logic purposes
```