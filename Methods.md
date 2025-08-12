A method represents a reusable piece of code.  

A method may have a return value and parameters.  
Return value represents the result of a method's execution.  

Parameters are values that are given to the method's code at the start of it's execution.  
Parameters are passed by value, so that the value of a variable will not change on the calling side, even if it is changed inside the method.

If a method does return value, it must call a `return` statement with a value.  
There must be no possible way for such a method to end without calling a `return` statement.  

If a method does not return value, it may call a `return` statement (without a value) to end prematurely.  

Method `Main` must always exist in any program, have no return value (`void`) and have no parameters.  
Any program will begin at `Main`.  

Syntax:  
```
(void|real) <MethodName>([<ParamName1>[, <ParamName2>[,...]]])
{
    <Method code>
}
```
Example:
```
void Main()
{
    yield;
    var a = Method1();
    Method2(a);
}

real Method1()
{
    return 2;
}

void Method2(input)
{
    Base.Setting = input;
}
```