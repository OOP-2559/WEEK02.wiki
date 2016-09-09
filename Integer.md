  - ใช้แทรตัวเลขจำนวนเต็ม
  - เป็นได้ทั้งแบบมีเครื่องหมาย **signed** และไม่มีเครื่องหมาย **unsigned**
  - ตัเลขจำนวนเต็ม มีให้เลือกใช้ได้หลายขนาด การใช้พื้นที่หน่วยตงามจำ ขึ้นกับขนาดของตัวเลข
  - ค่าเริ่มต้นของตัวแปรชนิดจำนวนเต็ม  (**int**)
    - `0` – (ชนิด integer)
     - except `0L` – (ชนิด `long`)

ชนิด | ขนาด  | ค่าต่ำสุด | ค่าสูงสุด
---- |---| --- |  ---
sbyte | signed 8-bit |  -128 | 127 
byte | unsigned 8-bit  |  0  |  255 
short | signed 16-bit | -32,768| 32,767
ushort | unsigned 16-bit | 0|65,535
int  | signed 32-bit | -2,147,483,648|2,147,483,647
uint | unsigned 32-bit | 0 | 4,294,967,295
long  | signed 64-bit |-9,223,372,036,854,775,808| 9,223,372,036,854,775,807
ulong | unsigned 64-bit |0|18,446,744,073,709,551,615


 
- _ตัวอย่าง: Measuring times_

```cs
byte centuries = 20;    // Usually a small number
ushort years = 2000;
uint days = 730480;
ulong hours = 17531520; // May be a very big number
Console.WriteLine("{0} centuries is {1} years," +
                  " or {2} days, or {3} hours.",
                  centuries, years, days, hours);
```
