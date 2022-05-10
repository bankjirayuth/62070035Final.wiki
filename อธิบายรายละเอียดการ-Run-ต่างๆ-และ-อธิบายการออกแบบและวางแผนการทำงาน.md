


# วิธีการ Run
1. clone project
2. Run command => `docker compose up -d`
3. เปิดดูที่ [http://localhost:3001/](http://localhost:3001/)
4. เปิดดูจำนวนการเรียกใช้ servie back end ด้วย Prometheus ที่ [http://localhost:9464/metrics](http://localhost:9464/metrics)
ทุกๆครั้งที่เปลี่ยนกดคณะจำนวนจะเพิ่ม
5.ถ้าหากต้องการเช็ค Prometheus ไปที่ [http://localhost:9090/targets](http://localhost:9090/targets) 

***

# อธิบายการออกแบบและวางแผนการทำงาน
**เลือกทำ Feature ค้นหาหลักสูตร|ปริญญาโท - โดยค้นหาด้วย 'คณะ'**
## แบ่ง Task การทำงาน โดยใช้ Notion
[See all tasks](https://branched-maple-c4a.notion.site/26d8ecc8b65f4243b15b8ffaa2b03b6b?v=dc09cfab376543448d55934f2cb961db)


## กำหนด User Flow
> 1. ผู้ใช้เข้าหน้า Website
> 1. ผู้ใช้จะเห็นหัวข้อ `ค้นหาหลักสูตร|ปริญญาโท` และ Dropdown box
> 1. ผู้ใช้คลิกที่ Dropdown box ที่มี label เขียนว่า `ค้นหาด้วย คณะ`
> 1. ผู้ใช้เลือกคณะที่ต้องการดูหลักสูตร จาก Dropdown box
> 1. ผู้ใช้จะเห็นหลักสูตรที่เปิดสอน

## กำหนด UI Flow
> 1. Website แสดงหน้าตาโดยมี หัวข้อ`ค้นหาหลักสูตร|ปริญญาโท` และ Dropdown box ที่มี label เขียนว่า `ค้นหาด้วย คณะ`
![1](https://media.discordapp.net/attachments/779389738796449842/973515202337308672/unknown.png)

***
> 2. เมื่อคลิก Dropdown box จะแสดงรายชื่อคณะที่มี

![2](https://media.discordapp.net/attachments/779389738796449842/973515376149299210/unknown.png)

***

> 3. เมื่อผู้ใช้เลือกคณะที่ต้องการดูหลักสูตร Web จะแสดงหัวข้อ `ผลการค้นหา` และหลักสูตรที่คณะนั้นเปิดสอน
![3](https://media.discordapp.net/attachments/779389738796449842/973515462057017354/unknown.png?width=769&height=676)

## Acceptance Test
| Case No. | Case Name | Case description | Input | Expected result | Test result |
| :--: | :----: | :-------:  | :---: | :-----: | :--: |
| 1 | ผู้ใช้เลือก คณะ | เลือกคณะที่ต้องการจาก Dropdown  | {เทคโนโลยีสารสนเทศ} | แสดงหลักสูตรที่คณะ เทคโนโลยีสารสนเทศ เปิดสอน | :heavy_check_mark:  |


