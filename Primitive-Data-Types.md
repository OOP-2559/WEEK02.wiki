# Primitive Data Types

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



##  Floating-Point / Decimal Floating-Point
- **Floating-point** types:
  - Represent **real numbers**
  - May be **signed** or **unsigned**
  - Have range of values and different **precision** depending on the size of memory used
  - Can behave abnormally in the calculations

 
- Floating-point types are:

Type | size  | Min | Max |Precision 
---- |---| --- |  --- |----
float | 32-bits|±1.5 × 10 <sup>-45</sup> |±3.4 × 10 <sup>38</sup> | 7 digits 
double |  64-bits|±5.0 × 10<sup>-324</sup>|±1.7 × 10<sup>308</sup>|  15-16 digits 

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
    - Min: `±1,0 × 10`<code><sup>-28</sup></code>
    - Max: `±7,9 × 10`<code><sup>28</sup></code>
    -Precision: **28-29 digits**
  - Used for financial calculations
  - No round-off errors
  - Almost no loss of precision
- The default value of `decimal` type is:
  - `0.0M` (`M` is the suffix for decimal numbers)

 
 

##  Boolean

- The **Boolean data type**:
  - Is declared by the `bool` keyword
  - Has two possible values: `true` and `false`
  - Is useful in logical expressions
- The default value is `false`
- _Example:_ boolean variables with values `true` and `false`:

```cs
int a = 1;
int b = 2;
bool greaterAB = (a > b);
Console.WriteLine(greaterAB);  // False
bool equalA1 = (a == 1);
Console.WriteLine(equalA1);    // True
```
 
##  Character

- The **character data type**:
  - Represents symbolic information
  - Is declared by the `char` keyword
  - Gives each symbol a corresponding integer code
  - Has a `'\0'` default value
  - Takes 16 bits of memory (from `U+0000` to `U+FFFF`)
 
 
# Characters and Codes
- _Example_: Symbols have unique Unicode codes:

```cs
char symbol = 'a';
Console.WriteLine("The code of '{0}' is: {1}",
    symbol, (int) symbol);

symbol = 'b';
Console.WriteLine("The code of '{0}' is: {1}",
    symbol, (int) symbol);

symbol = 'A';
Console.WriteLine("The code of '{0}' is: {1}",
    symbol, (int) symbol);


symbol = '0';
Console.WriteLine("The code of '{0}' is: {1}",
    symbol, (int) symbol);
```

<ul>
  <li class="fragment balloon" style="top: 35%; left: 51%">`'a'` has code value `97`</li>
  <li class="fragment balloon" style="top: 53%; left: 51%">`'b'` has code value `98`</li>
  <li class="fragment balloon" style="top: 70%; left: 51%">`'A'` has code value `65`</li>
  <li class="fragment balloon" style="top: 87%; left: 51%">`'0'` has code value `48`</li>
</ul>

 
##  String
- The **string data type**:
  - Represents a sequence of characters
  - Is declared by the `string` keyword
  - Has a default value `null` (no value)
- Strings are enclosed in quotes:

```cs
string s = "Microsoft .NET Framework";
```

- Strings can be concatenated
  - Using the `+` operator

 
- _Example:_ Concatenating the two names of a person to obtain his full name:
  - _Note_: a space is missing between the two names! We have to add it manually

```cs
string firstName = "Ivan";
string lastName = "Ivanov";
Console.WriteLine("Hello, {0}!\n", firstName);

string fullName = firstName + " " + lastName;
Console.WriteLine("Your full name is {0}.",
  fullName);
```

 

 

##  Object

- The object type:
  - Is declared by the `object` keyword
  - Is the base type of all other types
  - Can hold values of **any type**
 
 
- _Example_ of an object variable taking different types of data:

```cs
object dataContainer = 5;
Console.Write("The value of dataContainer is: ");
Console.WriteLine(dataContainer);

dataContainer = "Five";
Console.Write("The value of dataContainer is: ");
Console.WriteLine(dataContainer);
```
 

 

#References
https://github.com/TelerikAcademy/CSharp-Part-1/blob/master/Topics/02.%20Data-Types-and-Variables/slides/README.md