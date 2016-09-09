- ชนิดข้อมูล **Boolean**:
  - ประกาศโดยใช้คีย์เวิร์ด `bool`
  - มีค่าที่เป็นไปได้ 2 กรณีคือ   `true` และ `false`
  - **ในภาษา C แทน `false` ด้วยค่าศูนย์ และ `true` ด้วยค่าอื่นๆ แต่ใน C# ไม่ได้เป็นอย่างนั้น**
 
  - ใช้กับ logical expressions ต่างๆ 
- ค่าเริ่มต้นของ bool คือ `false`
- _ตัวอย่าง:_ ตัวแปรชนิด boolean 

```cs
int a = 1;
int b = 2;
bool greaterAB = (a > b);
Console.WriteLine(greaterAB);  // False
bool equalA1 = (a == 1);
Console.WriteLine(equalA1);    // True
```
 