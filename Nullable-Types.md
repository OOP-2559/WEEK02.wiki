<!-- section start -->
<!-- attr: { id:'nullable', class:'slide-section', showInPresentation: true, hasScriptWrapper: true } -->
# <a id="nullable"></a>Nullable Types
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic52.png" style="top:44.74%; left:5.61%; width:56.31%; z-index:-1" /> -->
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic53.png" style="top:40.56%; left:70.20%; width:27.88%; z-index:-1" /> -->
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic54.png" style="top:2.45%; left:75.79%; width:19.56%; z-index:-1" /> -->


<!-- attr: { showInPresentation: true } -->
<!-- # Nullable Types -->
- **Nullable** types are instances of the `System.Nullable` struct
  - Wrapper over the **primitive types**
  - E.g. `int?`, `double?`, etc.
- **Nullabe** type can represent the normal range of values for its underlying value type, plus an additional `null` value
- Useful when dealing with **Databases** or other structures that have default value `null`

<!-- attr: { showInPresentation: true, style:'font-size:0.9em' } -->
<!-- # Nullable Types – _Example_ -->
- _Example_ with **Integer**:

```cs
int? someInteger = null;
Console.WriteLine(
  "This is the integer with Null value -> "
	+ someInteger);
someInteger = 5;
Console.WriteLine(
  "This is the integer with value 5 -> "
	+  someInteger);
```

```cs
double? someDouble = null;
Console.WriteLine(
  "This is the real number with Null value -> "
  + someDouble);
someDouble = 2.5;
Console.WriteLine(
  "This is the real number with value 5 -> "
	+ someDouble);
```



<!-- attr: { class:'slide-section demo', showInPresentation: true, hasScriptWrapper: true } -->
<!-- # Nullable Types -->
## [Demo]()
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic55.png" style="top:45.84%; left:8.56%; width:37.13%; z-index:-1" /> -->
<!-- <img class="slide-image" showInPresentation="true"  src="imgs/pic56.png" style="top:49.18%; left:61.45%; width:33.81%; z-index:-1" /> -->
