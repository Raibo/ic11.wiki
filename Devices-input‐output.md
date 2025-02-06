There are many ways to read and write values from/to devices provided by Stationeer's ic10.  
Therefore, there are many ways to do so in ic11.  

## Referencing devices
There are different ways to access a device in ic11:
* Using `Base`. Will access the "base" device `db`. `Base.Pressure`.
* Using pin alias. `GasSensor.Pressure`, provided there is `pin GasSensor d0;`.
* Using pin index. `Pins[0].Pressure`, `Pins[variableIndex].Pressure`.
* Using device ID. `DeviceWithId(someId).Pressure`.
* Using batch, with just the device type. `DevicesOfType("StructureGasSensor").Pressure.Minimum`.
* Using batch, with device type and name. `DevicesOfType("StructureGasSensor").WithName("MySensor").Pressure.Minimum`.

Batch read modes are: Average, Sum, Minimum, Maximum.  

Batch type and name parameters can be provided by text or number.  
If text is provided, the compiler will calculate the hash automatically.  
Text names and types can be used around just like numbers (stored in constants, variables, passed as parameters, etc.) because they are converted to numbers by the compiler using the hash function anyway.  

## Reading and writing
Reading makes sense only if you use the read value.  
You can use it by saving it to a variable or passing as a parameter.  
In other words, reading a value from a device is an "expression".  

On the other hand, writing makes sense as an independent action, and does not return any value.  
So the write operation can be used as a "statement".

```
pin ControlSensor d0;
pin Pump d1;

void Main()
{
    // infinite cycle
    while(true)
    {
        // no point repeating the following code until the next tick comes
        yield;

        // various read operations
        var setting = Base.Setting;
        var pressure = Pins[setting].Pressure;
        var isUnderpressured = pressure <= ControlSensor.Pressure;

        // Write operation
        Pump.On = isUnderpressured;  // The pump is on only when isUnderpressured is true, so only when underpressured.
    }
}
```

Base.Setting can be provided directly as an index to the next read operation.  
However, this will not make the resulting ic10 assembly any shorter, but may hurt code readability.  
Still, this is an example of the mechanics of expressions and how you can nest them.  
```
var pressure = Pins[Base.Setting].Pressure;
```

You can go even further to the extreme and write it all in a single line.  
Again, this will make the code somewhat harder to read in this case, but can be used in other cases.  
Remember, you don't need to save on the code lines in ic11, and the compilation result of the following code is the same.  
```
Pump.On = Pins[Base.Setting].Pressure <= ControlSensor.Pressure;
```