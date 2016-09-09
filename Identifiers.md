# <a id="identifiers"></a>Identifiers

- Identifiers may consist of:
  - Letters (Unicode)
  - Digits `[0-9]`
  - Underscore `_`
- Identifiers
  - Must begin with either a letter or an underscore
  - Cannot be a C# keyword

<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic38.png" style="top:19.39%; left:67.37%; width:30%; z-index:-1; border-radius: 15px" /> -->


<!-- attr: { showInPresentation: true } -->
<!-- # Identifiers -->
- Identifiers
  - Should have a descriptive name
  - It is recommended to use only Latin letters
  - Should be neither too long nor too short
- _Note_:
  - In C# small letters are considered different than the capital letters (case sensitivity)


<!-- attr: { showInPresentation: true, style: 'font-size: 0.9em' } -->
<!-- # Identifiers – _Examples_ -->
- _Examples_ of correct identifiers:

```cs
int New = 2; // Here N is capital
int _2Pac; // This identifiers begins with _
string поздрав = "Hello"; // Unicode symbols used

// The following is more appropriate:
string greeting = "Hello";
int n = 100; // Undescriptive
int numberOfClients = 100; // Descriptive

// Overdescriptive identifier:
int numberOfPrivateClientOfTheFirm = 100;
```

- _Examples_ of incorrect identifiers:

```cs
int new;  // new is a keyword
int 2Pac; // Cannot begin with a digit
```


<!-- section start -->

<!-- attr: { id:'assign', class:'slide-section', showInPresentation: true, hasScriptWrapper: true } -->
<!-- # <a id="assign"></a>Assigning Values To Variables -->


<!-- attr: { showInPresentation: true, hasScriptWrapper: true, style: 'font-size: 0.9em' } -->
# Assigning Values
- Assigning of values to variables
  - Is achieved by the `=` operator
- The `=` operator has
  - Variable identifier on the left
  - Value of the corresponding data type on the right
  - Could be used in a cascade calling, where assigning is done from right to left

```cs
int firstValue = 3;
int secondValue;

secondValue = firstValue;

firstValue = secondValue = 3; // Avoid this!
```


<!-- attr: { showInPresentation: true, hasScriptWrapper: true, style: 'font-size: 0.8em' } -->
# Initializing Variables

- Initializing
  - Is assigning of initial value
  - Must be done before the variable is used!
  - By using the `new` keyword

    ```cs
    int num = new int(); // num = 0
    ```
  - By using a literal expression

    ```cs
    float heightInMeters = 1.74f;
    ```
  - By referring to an already initialized variable

    ```cs
    string greeting = "Hello World!";
    string message = greeting;
    ```

<!-- attr: { class:'slide-section demo', showInPresentation: true, hasScriptWrapper: true } -->
<!-- # Assigning and Initializing Variables -->
## [Demo]()
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic44.png" style="top:40.55%; left: 6%; width:25.65%; z-index:-1; border: 3px solid yellowgreen" /> -->
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic45.png" style="top:40.55%; right: 6%; width:23.80%; z-index:-1; border: 3px solid yellowgreen" /> -->

