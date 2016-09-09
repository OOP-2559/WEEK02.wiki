## ข้อมูลชนิด Object

- The object type:
  - กำหนดด้วยคีย์เวิร์ด `object` keyword
  - เป็นชนิดพื้นฐาน (base) สำหรับข้อมูลชนิดอื่นๆ ทุกชนิด 
  - **สามารถเก็บข้อมูลชนิดใดก็ได้**
 

 

- _ตัวอย่าง_ การใช้ object variable เก็บค่าตัวแปรชนิดต่างๆ:

```cs
object dataContainer = 5;
Console.Write("The value of dataContainer is: ");
Console.WriteLine(dataContainer);

dataContainer = "Five";
Console.Write("The value of dataContainer is: ");
Console.WriteLine(dataContainer);
```