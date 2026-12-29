# ASVS-16.3.1 (การบันทึก Log เหตุการณ์การยืนยันตัวตน / Authentication Logging)
> เนื้อหาจากเอกสารอ้างอิง (OWASP ASVS Version 5.0.0) | หมวดหมู่: V16 Security Logging and Error Handling > V16.3 Security Events
>
> "Verify that all authentication operations are logged, including successful and unsuccessful attempts. Additional metadata, such as the type of authentication or factors used, should also be collected."

_เอกสาร OWASP ASVS 5.0.0 หน้า 91 ข้อ 16.3.1 ระบุว่า ระบบต้องบันทึกเหตุการณ์การตรวจสอบสิทธิ์ทั้งหมด รวมถึงความพยายามที่สำเร็จและไม่สำเร็จ พร้อมเก็บข้อมูลประกอบเพิ่มเติม เช่น ประเภทของการตรวจสอบสิทธิ์หรือปัจจัยยืนยันตัวตนที่ใช้ ข้อกำหนดนี้อยู่ในระดับ Level 2 (L2) _
