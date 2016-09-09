##  ข้อมูลชนิดสตริง
- The **string data type**:
  - ข้อมูลชนิด string เก็บอักขระที่ต่อเนื่องกันเป็นข้อความ
  - กำหนดโดยคีย์เวิร์ด `string` 
  - มีค่าเริ่มต้นเป็น `null` (ไม่มีอักขระใดๆ)
- Strings จะต้องอยู่ภายใต้เครื่องหมายคำพูด:

  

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