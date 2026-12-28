---

### `ASVS-16.3.1.md`

```
# ASVS-16.3.1: การบันทึก Log เหตุการณ์การยืนยันตัวตน (Authentication Logging)

- **มาตรฐานอ้างอิง:** OWASP Application Security Verification Standard (ASVS) Version 5.0.0 (May 2025)
- **หมวดหมู่:** V16 Security Logging and Error Handling > V16.3 Security Events
- **ระดับ (Level):** Level 2

---

## 1. ข้อกำหนดจากมาตรฐาน (Original Requirement)
> Verify that all authentication operations are logged, including successful and unsuccessful attempts. Additional metadata, such as the type of authentication or factors used, should also be collected.

---

## 2. รายละเอียดสำหรับนำมาเป็น Security Requirement

### 2.1 คำอธิบายจาก AI ตัวที่ 1 (Gemini)
จากกรอบของ ASVS 5.0.0 หมวด V16 ระบุว่า **Security Logs** แตกต่างจาก Error หรือ Performance Logs โดยมีวัตถุประสงค์เพื่อสนับสนุนการตรวจจับพฤติกรรมที่น่าสงสัย (Detection), การสืบสวนเหตุการณ์ (Investigation) และการปฏิบัติตามข้อกำหนด (Compliance) ดังนั้นระบบต้อง:
1. **บันทึกทุกผลลัพธ์:** เก็บ Log ทุกการดำเนินการยืนยันตัวตน ทั้งกรณีที่ **สำเร็จ (Success)** และ **ไม่สำเร็จ (Failure)**
2. **เก็บข้อมูลประกอบ (Metadata):** ควรเก็บข้อมูลเพิ่มเติม เช่น ประเภทของการยืนยันตัวตน (`auth_type`), Factor ที่ใช้ (`password`, `totp`, `passkey`), เวลาที่เกิดเหตุการณ์แบบ UTC, ชื่อผู้ใช้หรือ `user_id`, IP Address และ User-Agent
3. **ใช้รูปแบบที่วิเคราะห์ต่อได้ง่าย:** บันทึกเป็น Structured Log (เช่น JSON) เพื่อส่งต่อให้ระบบ Monitoring/SIEM (หมายเหตุ: การทำ Alerting และ Correlation บน SIEM อยู่นอกขอบเขตของ ASVS)
4. **ไม่บันทึกข้อมูลลับ:** ห้ามบันทึกรหัสผ่าน, OTP หรือ Session Token ลงใน Log เด็ดขาด

### 2.2 คำอธิบายจาก AI ตัวที่ 2 (ChatGPT / Claude / AI ตัวอื่น)
> *(ให้นำข้อความ Original Requirement ด้านบนไปถาม AI ตัวที่ 2 แล้วนำคำตอบมาใส่และเรียบเรียงในส่วนนี้ เช่น มุมมองเรื่องการป้องกัน Log Injection หรือการเก็บรักษา Log ให้ปลอดภัย)*

### 2.3 สรุปเป็น Security Requirement ของตัวเอง
> *(สามารถปรับแก้สำนวนให้เป็นภาษาของคุณเองได้)*
ระบบต้องบันทึก Security Log ทุกครั้งที่มีการยืนยันตัวตน (Login, Logout, MFA) ทั้งกรณีที่ผ่านและไม่ผ่าน โดยจัดเก็บในรูปแบบ JSON ที่ระบุเวลา (UTC), สถานะ, สาเหตุที่ล้มเหลว, วิธีการยืนยันตัวตน/Factor ที่ใช้ และ IP Address เพื่อใช้ตรวจสอบย้อนหลังเมื่อเกิดความผิดปกติ ทั้งนี้ห้ามบันทึกรหัสผ่านหรือข้อมูลลับใดๆ ลงใน Log โดยเด็ดขาด

---

## 3. ตัวอย่างเปรียบเทียบ (Vulnerable vs Secure)

### ❌ ตัวอย่าง Log ที่ไม่ปลอดภัย (Vulnerable Logging)
```text
# ปัญหาที่ 1: ข้อมูลน้อยเกินไป ไม่สามารถระบุผู้กระทำ เวลา หรือสาเหตุได้
Login failed!

# ปัญหาที่ 2: อันตรายมาก มีการบันทึกรหัสผ่านจริงของผู้ใช้ลงใน Log
[2026-12-28 15:39:00] User alice@example.com failed login with password='MySecretPassword123!'
