##  Integer
  - Represent **integer numbers**
  - May be **signed** or **unsigned**
  - Have range of values, depending on the size of memory used
- The default value of integer types is:
  - `0` – for integer types
    - except `0L` – for the `long` type

Type | size  | Min | Max
---- |---| --- |  ---
sbyte | signed 8-bit |  -128 | 127 
byte | unsigned 8-bit  |  0  |  255 
short | signed 16-bit | -32,768| 32,767
ushort | unsigned 16-bit | 0|65,535
int  | signed 32-bit | -2,147,483,648|2,147,483,647
uint | unsigned 32-bit | 0 | 4,294,967,295
long  | signed 64-bit |-9,223,372,036,854,775,808| 9,223,372,036,854,775,807
ulong | unsigned 64-bit |0|18,446,744,073,709,551,615


<!-- # Integer Types: _Example_ -->
- Depending on the unit of measure we may use different data types:

- _Example: Measuring times_

```cs
byte centuries = 20;    // Usually a small number
ushort years = 2000;
uint days = 730480;
ulong hours = 17531520; // May be a very big number
Console.WriteLine("{0} centuries is {1} years," +
                  " or {2} days, or {3} hours.",
                  centuries, years, days, hours);
```
