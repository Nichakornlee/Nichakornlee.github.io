 #  Let's Collab
สร้าง User ของตัวเองบน Linux Server และทดสอบให้สมาชิกในกลุ่มทั้ง 4 คน SSH เข้ามาพร้อมกันจากคนละอุปกรณ์และคนละแอปพลิเคชัน
## ข้อมูลเครื่องเซิร์ฟเวอร์ที่ใช้ทดสอบ
- **Server:** ระบบปฏิบัติการ (Server):CentOS 7 บน VirtualBox (กำหนดค่าเครือข่ายเป็น Bridged Adapter ภายในเครือข่าย Wi-Fi เดียวกัน)
- **Server IP:** 10.64.189.79 (Port 22)

| User | แอป / ระบบที่ใช้ | Terminal | IP ใน `who` |
|------|------------------|----------|-------------|
| `nichakorn` | PowerShell (Windows) | pts/0 | 10.64.189.33 |
| `pakawat` | Termius (Windows) | pts/1 | 10.64.189.163 |
| `auparima` | git bash (Windows) | pts/2 | 10.64.189.90 |
| `phannakorn` | PuTTY (Windows) | pts/3 | 10.64.189.43 | 

## ขั้นตอนการทดลอง
**1. เตรียมความพร้อมของเครื่องเซิร์ฟเวอร์:** ตรวจสอบหมายเลข IP ของเครื่อง CentOS 7 และตรวจสอบว่าบริการ SSH (sshd) พร้อมทำงานอยู่

**2.สร้าง user ตามชื่อของแต่ละคนและตั้งรหัสผ่านด้วย root**

**3.ให้ทุกคนเชื่อมต่อ SSH เข้ามาที่ IP ของเซิร์ฟเวอร์พร้อมกันจากคนละแอป/อุปกรณ์**

 ```bash
 useradd username
passwd username
   ```

## ผลการทดลอง
### ผล run คำสั่ง `who` บน Server
![](images/root.png)

### ผล run คำสั่ง 'who' ฝั่ง User
**1. nichakorn - PowerShell (Windows)**
![](images/powershell.png)


**2. pakawat - Termius (Windows)**
![](images/termiuss.png)


**3. auparima - git bash (Windows)**
![](images/git.png)

**4. phannakorn - PuTTY (Windows)**
![](images/puttt.png)

