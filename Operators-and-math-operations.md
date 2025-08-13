## Operators
ic11 provides a variety of operators.  
Unary:  
* `-` - negative (e.g. `-1`, `-variable`)
* `!` - logic NOT
* `~` - bitwise NOT

Binary:
* `+`
* `-`
* `*`
* `/`
* `%` - modulo (see ic10 `mod`)
* `==`
* `!=`
* `>`
* `>=`
* `<`
* `<=`
* `<<`, `<<l` - logic left shift
* `>>`, `>>l` - logic right shift
* `<<a` - arithmetic left shift
* `>>a` - arithmetic right shift
* `&` - bitwise AND (can be used for boolean logic)
* `|` - bitwise OR (can be used for boolean logic)
* `^` - bitwise XOR (can only be used for boolean logic if all truthful numbers are exactly `1`)

Ternary:
* `?` - select, e.g. `a = b ? c : d`, if b is `true`, then the result is `c`, otherwise `d`.  
Note that _both_ `c` and `d` will be calculated beforehand, which matters if they are expressions. If you need only one of them be calculated, use `if`.    
(see ic10 `select`)  
* `~=`, `~==` - approximately equal, e.g. `areEqual = a ~= b : 0.1` will consider `a` and `b` equal up until they differ more than by 10%. (10% because `c` = 0.1 in this example)  
That 10% is calculated from the largest absolute value between the two. E.g. `a` = -100, `b` = 10, the 10% will be calculated using `abs(a) * 0.1`, so 10.  
For example, `100 ~= 90 : 0.1` is `true` or `1`, because the biggest number is 100, then tolerance 100 * 0.1 = 10, and the difference between 100 and 90 is not more than 10.  
(see ic10 `sap`)  
* `~!=` - approximately not equal. The exact opposite of "approximately equal". (see ic10 `sna`)


## ic10 native operations
ic10 language contains great many various math operations, e.g. `sin`, `abs`, `sqrt`, etc.  
ic11 language supports them all.  
To invoke a native math operation, simply use it's ic10 name in code and provide parameters in parenthesis.  
```
var squareRoot = sqrt(a);
var angle = atan2(y, x);
var randomNumber = rand();
```

`sleep(seconds);`, `yield;`, `hcf;` are also supported.