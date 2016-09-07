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

# Compiling Source Code
- The process of **compiling** includes:
  - Syntactic checks
  - Type safety checks
  - Translation of the source code to lower level language (MSIL)
  - Creating of executable files (assemblies)
- You can start compilation by
  - Using **Build->Build Solution/Project**
  - Pressing **[F6]** or **[Shift+Ctrl+B]**


# Running Programs
- The process of **running** application includes:
  - Compiling (if project not compiled)
  - Starting the application
- You can run application by:
  - Using **Debug->Start** menu
  - By pressing **[F5]** or **[Ctrl+F5]**
  - _Note_: Not all types of projects are startable!

# Debugging The Code
- The process of **debugging** application includes:
  - Spotting an error
  - Finding the lines of code that cause the error
  - Fixing the code
  - Testing to check if the error is gone and no errors are introduced
- Iterative and continuous process

# Debugging in Visual Studio
- Visual Studio has built-in debugger
- It provides:
  - Breakpoints
  - Ability to trace the code execution
  - Ability to inspect variables at runtime

#References
https://github.com/engedu/CSharp-Part-1/edit/master/Topics/01.%20Introduction-to-Programming/slides/README.md