- ชนิดข้อมูล **character**:
  - แทนค่าหรือข้อมูลด้วยตัวอักษร
  - ประกาศด้วยคีย์เวิร์ด `char` 
  - แต่ละสัญลักษณ์หรือักษร จะถูกแทนที่ด้วยตัวเลข integer 
  - **แต่การใช้ตัวอักษร จะทำให้ใช้ง่ายกว่า และไม่ไปซ้ำกับค่าคงที่ ในกรณีที่ใช้ตั้งเป็นชื่อตัวแปร**
  - ค่าเริ่มต้นคือ `'\0'` 
  - ใช้หน่วยความจำ 16 bits (จาก `U+0000` ถึง `U+FFFF`) 
  - สามารถแทนอักษรได้ทุกภาษาทั่วโลก
 
 
# Characters and Codes
- _ตัวอย่าง_: 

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
