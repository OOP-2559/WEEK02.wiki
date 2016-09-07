#Visual Studio
![](https://github.com/OOP-2559/WEEK02/blob/master/imgs/VisualStudio.JPG)
- Visual Studio มีลักษณะเป็น `I`ntegrated `D`evelopment `E`nvironment (IDE)
- เป็นเครื่องมือพัฒนาที่คอยช่วยในเรื่องต่อไปนี้: **&nbsp;**
  - เขียนโปรแกรม
  - ออกแบบ user interface
  - คอมไพล์โปรแกรม
  - Execute / test / debug applications
  - เรียกความช่วยเหลือ
  - จัดการไฟล์ต่างๆ ใน project

# ข้อดีของ Visual Studio
- เครื่องมือที่่ครบครัน สำหรับ:
  - เขียนโปรแกรมในภาษาต่างๆ (C#, VB, …)
  - ใช้ได้กับเทคโนโลยีที่หลากหลาย (Web, WPF, …)
  - ใช้ได้กับ platforms ที่หลากหลาย(.NET CF, Silverlight, …)
- รองรับการพัฒนาในทุกมิติ (coding, compiling, testing, debugging, deployment, version control, ...)
- ใช้งานง่าย!

# การสร้าง Console Application
`1.` ใน Visual studio เลือกเมนู File &rarr; New &rarr; Project ...

`2.` เลือก C# console application

`3.` เลือก project directory และตั้งชื่อ 

![](https://github.com/OOP-2559/WEEK02/blob/master/imgs/firstProgram.JPG)
- Visual Studio จะเขียน source code บางส่วนมาให้ พร้อมรันได้ทันที แต่... 
  - Namespace อาจไม่จำเป็น
  - อาจต้องเปลี่ยนขื่อคลาส (ที่เขียนมาให้คือ Program)
  - ประโยค usings ที่จำเป็นมีเพียง using System;

# การ Compile โปรแกรม
- กระบวนการ **compiling** ประกอบด้วย:
  - Syntactic checks
  - Type safety checks
  - การแปลไปเป็นภาษาระดับต่ำกว่า แต่ยังไม่ใช่ภาษาเครื่อง(MSIL)
  - สร้างไฟล์ที่ทำงานได้ (assemblies)
-  การคอมไพล์ทำได้โดย
  - ใช้เมนู **Build->Build Solution/Project**
  - กด **[F6]** หรือ **[Shift+Ctrl+B]**


# การรันโปรแกรม
- กระบวนการ **รันโปรแกรม** ประกอบด้วย:
  - คอมไพล์  (ถ้ายังไม่ได้ทำ)
  - เรียกโปรแกรมขึ้นมาทำงาน
- วิธีการรันโปรแกรม:
  - เลือกเมนู **Debug->Start** 
  - กด **[F5]** หรือ **[Ctrl+F5]**
  - _หมายเหตุ_: โปรแกรมบางชนิด ไม่สามารถรันได้ด้วยตัวเอง

# การดีบัดโปรแกรม
- กระบวนการ **debugging** โปรแกรมประกอบด้วย:
  - ค้นหาอาการที่ผิด
  - หาบรรทัดที่ผิด
  - แก้ที่ผิด
  - ทดสอบว่าการแก้ที่ผิดสำเร็จ และรันโปรแกรมได้โดยไม่ผิดอีก 
- เป็นกระบวนการที่อาจต้องทำซ้ำๆ หลายครั้ง

# การดีบักใน Visual Studio
- Visual Studio มี debugger ในตัว
- ประกอบด้วย:
  - Breakpoints
  - ความสามารถในการติดตามเส้นทางการทำงานของโปรแกรม
  - ความสามารถในการประเมินค่าตัวแปรขณะทำงาน

#อ้างอิง
https://github.com/engedu/CSharp-Part-1/edit/master/Topics/01.%20Introduction-to-Programming/slides/README.md