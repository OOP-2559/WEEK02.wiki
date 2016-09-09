<!-- section start -->
<!-- attr: { id:'dynamic', class:'slide-section', showInPresentation: true, hasScriptWrapper: true } -->
# <a id="dynamic"></a>Dynamic Types in _C#_
## Types Holding Anything & Evaluated at Runtime


<!-- attr: { showInPresentation: true } -->
<!-- # Dynamic Types -->
- **Dynamic types** in C# (keyword `dynamic`)
  - Can hold anything (string, number, object, function / method reference)
  - Operations evaluated at runtime
  - Behave like types in JavaScript / PHP

```cs
dynamic a = 5;
dynamic b = 3;
Console.WriteLine(a + b); // 8 (sum of integers)
a = "5";
b = 3;
Console.WriteLine(a + b); // 53 (string concatenation)
```



<!-- attr: { class:'slide-section demo', showInPresentation: true, hasScriptWrapper: true } -->
<!-- # Dynamic Types -->
## [Demo]()

<!-- section start  -->

<!-- attr: { class:'slide-section', showInPresentation: true, hasScriptWrapper: true } -->
<!-- # Primitive Data Types and Variables
## Questions? -->
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic59.png" style="top:47.60%; left:1.87%; width:29.97%; z-index:-1; border-radius: 20px" /> -->
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic60.png" style="top:46.21%; left:77.66%; width:29.97%; z-index:-1; border-radius: 20px" /> -->
