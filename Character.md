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
