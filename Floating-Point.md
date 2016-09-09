##  Floating-Point / Decimal Floating-Point
- **Floating-point** types:
  - Represent **real numbers**
  - May be **signed** or **unsigned**
  - Have range of values and different **precision** depending on the size of memory used
  - Can behave abnormally in the calculations

 
- Floating-point types are:

Type | size  | Min | Max |Precision 
---- |---| --- |  --- |----
float | 32-bits|±1.5 × 10 <sup>-45</sup> |±3.4 × 10 <sup>38</sup> | 7 digits 
double |  64-bits|±5.0 × 10<sup>-324</sup>|±1.7 × 10<sup>308</sup>|  15-16 digits 

- The default value of floating-point types:
  - Is `0.0F` for the `float` type
  - Is `0.0D` for the `double` type

<!-- attr: { showInPresentation: true, hasScriptWrapper: true, style:"font-size: 0.95em" } -->
# PI Precision – _Example_

- See below the difference in precision when using `float` and `double`:
- _Note_: The `f` suffix in the first statement!
  - Real numbers are by default interpreted as `double`!
  - One should **explicitly** convert them to `float`

```cs
float floatPI = 3.141592653589793238f;
double doublePI = 3.141592653589793238;
Console.WriteLine("Float PI is: {0}", floatPI);
Console.WriteLine("Double PI is: {0}", doublePI);
```
# Abnormalities in the Floating-Point Calculations
- Sometimes abnormalities can be observed when using floating-point numbers
  - Comparing floating-point numbers can not be performed directly with the `==` operator
- _Example_:

```cs
double a = 1.0f;
double b = 0.33f;
double sum = 1.33f;
bool equal = (a+b == sum); // False!!!
Console.WriteLine("a+b={0}  sum={1}  equal={2}",
                  a+b, sum, equal);
```
<!-- attr: { showInPresentation: true, hasScriptWrapper: true } -->
# Decimal Floating-Point Types
- There is a special decimal floating-point real number type in C#:
  - `decimal` (128-bits)
    - Min: `±1,0 × 10`<code><sup>-28</sup></code>
    - Max: `±7,9 × 10`<code><sup>28</sup></code>
    -Precision: **28-29 digits**
  - Used for financial calculations
  - No round-off errors
  - Almost no loss of precision
- The default value of `decimal` type is:
  - `0.0M` (`M` is the suffix for decimal numbers)

 