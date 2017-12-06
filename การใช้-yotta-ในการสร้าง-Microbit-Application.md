Yotta ถูกสร้างด้วยภาษา Python โดยรุ่นใช้งานคือ Python2.7 (Python3.X ในขณะที่เขียนนี้ กำลังทำการทดสอบ) ศึกษาขั้นตอนการติดตั้งได้จากเว็บไซต์ http://docs.yottabuild.org/

### การสร้าง Project ด้วย Yotta  
1. สร้าง folder สำหรับ Project เช่น yt-hello ฯล
2. เข้าไปใน folder ตามข้อ 1 แล้วใช้คำสั่ง
> $ yt  init

ท่านจะถูกตั้งคำถาม  ข้อสังเกตุในคำถาม “Is this an executable ?”  ให้ตอบ “yes” 
เสร็จในขั้นตอนนี้ท่านจะได้เห็นโฟลเดอร์ source, test และไฟล์ module.json ที่ yotta สร้างขึ้น

3.  ดาวน์โหลด dependencies ของ micro:bit 

>  $ yt target bbc-microbit-classic-gcc

คำสั่งนี้จะทำให้ yotta สร้างโฟลเดอร์ชื่อ  yotta_targets และ ไฟล์ .yotta.json ซึ่งเป็น hidden file (อาจมองไม่เห็น)

>  $ yt install lancaster-university/microbit

คำสั่งนี้  yotta จะสร้างโฟลเดอร์ชื่อ yotta_modules ขึ้นมา ภายในจะมี libraries ต่าง ๆ ที่เราต้องใช้เพื่อสร้างโปรแกรม

4. ทดลองสร้างโปรแกรมแรกด้วย Hello World 

> $ cd source<br />
> $ sudo nano  main.cpp (ใช้ชื่ออื่นก็ได้)

พิมพ์ชุดคำสั่งตามนี้

`#include "MicroBit.h" ` <br />
`MicroBit uBit;`<br />
` int main(){`<br />
`    uBit.init();    `<br />
`    uBit.display.scroll("Hello");`<br />
`    release_fiber();`<br />
` }`<br />

บันทึกแล้ว 

>$ cd ..<br />
>$ yt clean<br />
>$ yt build<br />

แล้วก็รอจนเสร็จ Hex file ที่จะนำไปใช้จะอยู่ใน ./build/bbc-microbit-classic-gcc/source/ โดยชื่อจะตรงกับที่เรากำหนดไว้ในขั้นตอนที่สอง (คำสั่ง yt init) ตามด้วย -combined.hex เช่น yt-hello-combined.hex  สำเนา hex file นี้ไปวางบน micro:bit 

**หมายเหตุ** ในกรณีที่พบข้อผิดพลาดในการ build ด้วยข้อความ
`cstddef: No such file or directory`

อ้างอิงตาม https://github.com/bbcmicrobit/micr... แก้ปัญหาโดยใช้คำสั่ง

`sudo ln -s /usr/lib/arm-none-eabi/include/c++/4.9 /usr/lib/arm-none-eabi/include/c++/4.9.3`

