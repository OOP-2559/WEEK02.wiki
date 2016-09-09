##  ข้อมูลชนิดสตริง
- The **string data type**:
  - ข้อมูลชนิด string เก็บอักขระที่ต่อเนื่องกันเป็นข้อความ
  - กำหนดโดยคีย์เวิร์ด `string` 
  - มีค่าเริ่มต้นเป็น `null` (ไม่มีอักขระใดๆ)
- Strings จะต้องอยู่ภายใต้เครื่องหมายคำพูด:

  

```cs
string s = "Microsoft .NET Framework";
```

- String สามารถเชื่อมต่อกันได้
  - โดยใช้เครื่องหมาย +

 

- _ตัวอย่าง:_ การเชื่อมต่อชื่อบุคคล 2 ส่วนเข้าด้วยกันเพื่อให้ได้ชื่อเต็ม:
  - _หมายเหตุ_: ช่องว่างระหว่างชื่อเราจะต้องเขียนเองโดยการ ข้อเคาะ space bar

```cs
string firstName = "Ivan";
string lastName = "Ivanov";
Console.WriteLine("Hello, {0}!\n", firstName);

string fullName = firstName + " " + lastName;
Console.WriteLine("Your full name is {0}.",
  fullName);
```