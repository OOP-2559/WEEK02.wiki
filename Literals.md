# <a id="literals"></a>Literals
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic46.png" style="top:40%; left:24.5%; width:50%; z-index:-1; border: 5px solid white" /> -->


<!-- attr: { showInPresentation: true, hasScriptWrapper: true } -->
# What are Literals?
- Literals are:
  - Representations of values in the source code
- There are six types of literals
  - Boolean
  - Integer
  - Real
  - Character
  - String
  - The `null` literal

<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic47.png" style="top:39.67%; right: 14%; width:43.81%; z-index:-1" /> -->


<!-- attr: { showInPresentation: true, hasScriptWrapper: true } -->
# Boolean and Integer Literals
- The boolean literals are:
  - `true`
  - `false`
- The integer literals:
  - Are used for variables of type `int`, `uint`, `long`, and `ulong`
  - Consist of digits
  - May have a sign (`+`, `-`)
  - May be in a hexadecimal format

<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic48.png" style="top:10%; left:80.67%; width:18%; z-index:-1" /> -->


<!-- attr: { showInPresentation: true, hasScriptWrapper: true, style: 'font-size: 0.9em' } -->
# Integer Literals
- _Examples_ of integer literals
  - The `'0x'` and `'0X'` prefixes mean a hexadecimal value

    ```cs
    0xA8F1
    ```

  - The `'u'` and `'U'` suffixes mean a `ulong` or `uint` type
    ```cs
      12345678U
    ```

  - The `'l'` and `'L'` suffixes mean a `long` or `ulong` type

      ```cs
      9876543L
      ```

<!-- attr: { showInPresentation: true } -->
<!-- # Integer Literals – _Example_ -->
- _Note_: the letter `'l'` is easily confused with the digit `1` so it’s better to use `'L'`!!!

```cs
// The following variables are
// initialized with the same value:
int numberInHex = -0x10;
int numberInDec = -16;

// The following causes an error,
//because 234u is of type uint
int unsignedInt = 234u;

// The following causes an error,
//because 234L is of type long
int longInt = 234L;
```



<!-- attr: { showInPresentation: true } -->
# Real Literals
- The real literals:
  - Are used for values of type `float`, `double` and `decimal`
  - May consist of digits, a sign and `.`
  - May be in exponential notation: `6.02e+23`
- The `f` and `F` suffixes mean `float`
- The `d` and `D` suffixes mean `double`
- The `m` and `M` suffixes mean `decimal`
- The default interpretation is `double`


<!-- attr: { showInPresentation: true } -->
<!-- # Real Literals – _Example_ -->
- _Example_ of incorrect `float` literal:

```cs
// The following causes an error
// because 12.5 is double by default
float realNumber = 12.5;
```

- A correct way to assign floating-point value (using also the exponential format):

```cs
// The following is the correct
// way of assigning the value:
float realNumber = 12.5f;
// This is the same value in exponential format:
realNumber = 1.25e+7f;
```



<!-- attr: { showInPresentation: true, hasScriptWrapper: true } -->
# Character Literals
- The character literals:
  - Are used for values of the `char` type
  - Consist of two single quotes surrounding the character value: `'<value>'`
- The value may be:
  - Symbol
  - The code of the symbol
  - Escaping sequence


<!-- attr: { showInPresentation: true } -->
# Escaping Sequences
- Escaping sequences are:
  - Means of presenting a symbol that is usually interpreted otherwise (like `'`)
  - Means of presenting system symbols (like the new line symbol)
- Common escaping sequences are:
  - `\'` for single quote `\"` for double quote
  - `\\` for backslash `\n` for new line
  - `\uXXXX` for denoting any other Unicode symbol


<!-- attr: { showInPresentation: true } -->
<!-- # Character Literals – _Example_ -->
- _Examples_ of different character literals:

```cs
char symbol = 'a'; // An ordinary symbol
symbol = '\u006F'; // Unicode symbol code in a			      // hexadecimal format (letter 'o')
symbol = '\u8449'; // 葉 (Leaf in Traditional Chinese)
symbol = '\''; // Assigning the single quote symbol
symbol = '\\'; // Assigning the backslash symbol
symbol = '\n'; // Assigning new line symbol
symbol = '\t'; // Assigning TAB symbol
symbol = "a"; // Incorrect: use single quotes
```



<!-- attr: { hasScriptWrapper: true, showInPresentation: true } -->
# String Literals
- String literals:
  - Are used for values of the string type
  - Consist of two double quotes surrounding the value: `"<value>"`
  - May have a `@` prefix which ignores the used escaping sequences: `@"<value>"`
- The value is a sequence of character literals

```cs
string s = "I am a sting literal";
```



<!-- attr: { showInPresentation: true } -->
<!-- # String Literals – _Example_ -->
- Benefits of quoted strings (the `@` prefix):
- In quoted strings `\"` is used instead of `""`!

```cs
// Here is a string literal using escape sequences
string quotation = "\"Hello, Jude\", he said.";
string path = "C:\\WINNT\\Darts\\Darts.exe";

// Here is an example of the usage of @
quotation = @"""Hello, Jimmy!"", she answered.";
path = @"C:\WINNT\Darts\Darts.exe";

string str = @"some
		text";
```

