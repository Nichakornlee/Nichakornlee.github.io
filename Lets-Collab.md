

# Let's Collab
### สร้าง User ของสมาชิกในกลุ่มบน Linux Server และทดสอบให้สมาชิกในกลุ่มทั้ง 4 คน SSH เข้ามาพร้อมกันจากคนละอุปกรณ์และคนละแอปพลิเคชัน
## ข้อมูลเครื่องเซิร์ฟเวอร์ที่ใช้ทดสอบ
- **ระบบปฏิบัติการ (Server):** CentOS 7 บน VirtualBox (กำหนดค่าเครือข่ายเป็น Bridged Adapter ภายในเครือข่าย Wi-Fi เดียวกัน)
- **Server IP:** 10.64.189.79 

| User | แอป / ระบบที่ใช้ | Terminal | IP  |
|------|------------------|----------|-------------|
| `nichakorn` | PowerShell (Windows) | pts/0 | 10.64.189.33 |
| `pakawat` | PuTTY (Windows) | pts/1 | 10.64.189.163 |
| `auparima` | git bash (Windows) | pts/2 | 10.64.189.90 |
| `phannakorn` | Termius (Windows) | pts/3 | 10.64.189.43 | 

## ขั้นตอนการทดลอง
**1. ตรวจสอบหมายเลข IP ของเครื่อง CentOS 7:**  ใช้คำสั่ง `ifconfig` เพื่อดูเลข IP สำหรับใช้เชื่อมต่อ 

**2. สร้าง user ตามชื่อของแต่ละคนและตั้งรหัสผ่านด้วย root**
 ```bash
 useradd username
 passwd username
   ```

**3. ให้ทุกคนเชื่อมต่อ SSH เข้ามาที่ IP ของเซิร์ฟเวอร์พร้อมกันจากคนละแอป/อุปกรณ์**
 ```bash
ssh <username>@<server-ip>
  ```
**4.ตรวจสอบผู้ใช้งานที่ออนไลน์อยู่พร้อมกันด้วยคำสั่ง `who` :**  ระบบจะแสดงรายชื่อ user ทุกคนที่เชื่อมต่อค้างไว้ พร้อม Terminal (pts/0, pts/1, ...) และเลข IP ของแต่ละเครื่อง


## ผลการทดลอง
### การ Add User
![](images/adduser1.png)

![](images/adduser2.png)

### ผล run คำสั่ง `who` บน Server
![](images/root.png)

### ผล run คำสั่ง `who` ฝั่ง User
**1. nichakorn - PowerShell (Windows)**
![](images/powershell.png)


**2. pakawat - PuTTY (Windows)**   
![](images/puttt.png)


**3. auparima - git bash (Windows)**
![](images/git.png)

**4. phannakorn - Termius (Windows)**
![](images/termiuss.png)


## รายชื่อสมาชิกในกลุ่ม

| No | Fullname | Student ID | Github Page |
|:--:| :---     | :-------:  | :---:        |
| 1  | Phannakorn Daranoi | 6630250257 | [phannakorn](https://phannakorn0257.github.io/Lets-Collab) |
| 2  | Pakawat Chavapattanagul | 6630250346 | [pakawat](https://rapbeerpakawat-max.github.io/Lets-Collab) |
| 3  | Auparima Iithianuntakasem | 6630250541 | [auparima](https://midrakfanpleng.github.io/Lets-Collab) |
| 4  | Nichakorn Chaichalong | 6630250567 | [nichakorn](https://nichakornlee.github.io/Lets-Collab) | 

