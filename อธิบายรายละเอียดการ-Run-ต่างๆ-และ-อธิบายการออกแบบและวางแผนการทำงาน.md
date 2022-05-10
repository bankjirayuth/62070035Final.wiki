# อธิบายการออกแบบและวางแผนการทำงาน
### เลือกทำ Feature ค้นหาหลักสูตร|ปริญญาโท - โดยค้นหาด้วย 'คณะ'
1. กำหนดเป้าหมายของการพัฒนาว่าอยากจะให้ซอฟต์แวร์ที่สร้างทำอะไรได้บ้าง ในที่นี้กำหนดให้สามารถค้นหาหลักสูตรได้ด้วยการระบุ 'คณะ'
2. แบ่ง Task การทำงาน โดยใช้ Notion ได้แก่
> 1. Design Frontend 
> 1. Design Backend
> 1. Design acceptance test
> 1. Design test level
> 1. Develop Frontend with React
> 1. Develop Backend with Node.js (express)
> 1. Testing Frontend (Unit testing, Component testing)
> 1. ทำ Dockerfile

3. กำหนด User Flow
> 1. ผู้ใช้เข้าหน้า Website
> 1. ผู้ใช้จะเห็นหัวข้อ `ค้นหาหลักสูตรที่เปิด` และ Dropdown box
> 1. ผู้ใช้คลิกที่ Dropdown box ที่มี label เขียนว่า `ค้นหาด้วย คณะ`
> 1. ผู้ใช้เลือกคณะที่ต้องการดูหลักสูตร จาก Dropdown box
> 1. ผู้ใช้จะเห็นหลักสูตรที่เปิดสอน

4. กำหนด UI Flow
> 1. Website แสดงหน้าตาโดยมี หัวข้อ`ค้นหาหลักสูตรที่เปิด` และ Dropdown box ที่มี label เขียนว่า `ค้นหาด้วย คณะ`
> 1. เมื่อคลิก Dropdown box จะแสดงรายชื่อคณะที่มี
> 1. เมื่อผู้ใช้เลือกคณะที่ต้องการดูหลักสูตร Web จะแสดง หลักสูตรที่คณะนั้นเปิดสอน
