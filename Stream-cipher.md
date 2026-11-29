# Stream Cipher

## 1. นิยามตาม CISSP Glossary (ISC2)
> **Stream Cipher:** A symmetric key cipher where plaintext digits are combined with a pseudorandom cipher digit stream (keystream). In a stream cipher, each plaintext digit is encrypted one at a time with the corresponding digit of the keystream, to give a digit of the ciphertext stream.

*(หมายเหตุ: แนะนำให้เข้าไปตรวจสอบตัวสะกดเป๊ะๆ ในหน้าเว็บ ISC2 CISSP Glossary อีกครั้งเพื่อความชัวร์ครับ)*

---

## 2. นิยามจากแหล่งอื่นที่น่าเชื่อถือ (NIST Computer Security Resource Center)
> **Stream Cipher:** A symmetric encryption algorithm that operates on a continuous stream of data, typically encrypting one bit or one byte at a time by combining the plaintext with a pseudorandom keystream using an exclusive-OR (XOR) operation.
> 
> *อ้างอิง: National Institute of Standards and Technology (NIST) - CSRC Glossary*

---

## 3. คำแปลด้วย GenAI (อย่างน้อย 2 เครื่องมือ)

### เครื่องมือที่ 1: Gemini
**คำแปล:**
**สตรีมไซเฟอร์ (Stream Cipher)** คืออัลกอริทึมการเข้ารหัสแบบสมมาตร (ใช้กุญแจเดียวกันในการเข้ารหัสและถอดรหัส) ที่ทำงานโดยการนำข้อมูลปกติ (Plaintext) มาเข้ารหัสทีละบิตหรือทีละไบต์อย่างต่อเนื่อง โดยนำข้อมูลนั้นมารวมกับชุดรหัสสุ่มเทียมที่เรียกว่า Keystream (มักใช้การดำเนินการทางตรรกศาสตร์แบบ XOR) เพื่อให้ได้ข้อมูลที่ถูกเข้ารหัสแล้ว (Ciphertext) ออกมาทีละส่วนตามลำดับ

### เครื่องมือที่ 2: ChatGPT
**คำแปล:**
**รหัสสตรีม (Stream Cipher)** เป็นวิธีการเข้ารหัสข้อมูลแบบสมมาตรที่ทำการเข้ารหัสข้อมูลทีละหน่วยย่อย (เช่น ทีละ 1 บิต หรือ 1 ไบต์) แทนที่จะเข้ารหัสทีละก้อนใหญ่ๆ โดยระบบจะสร้างสายข้อมูลสุ่มที่เรียกว่า Keystream ขึ้นมา แล้วนำไปรวมกับข้อมูลต้นฉบับทีละตัวเพื่อแปลงเป็นรหัสลับ ทำให้ทำงานได้รวดเร็วและเหมาะกับข้อมูลที่ส่งมาอย่างต่อเนื่อง

---

## 4. ตัวอย่างในโลกความเป็นจริง (ชีวิตประจำวันและชีวิตการทำงาน)

### ในชีวิตประจำวัน:
* **การโทรผ่านเครือข่ายมือถือ (Mobile Voice Calls):** เมื่อเราโทรคุยโทรศัพท์ผ่านเครือข่าย 4G/5G เสียงพูดของเราจะถูกแปลงเป็นข้อมูลดิจิทัลและส่งออกไปอย่างต่อเนื่องแบบเรียลไทม์ ระบบเครือข่ายจะใช้ Stream Cipher (เช่น อัลกอริทึม **SNOW 3G** หรือ **ZUC**) เพื่อเข้ารหัสเสียงพูดของเราทีละบิตทันที ป้องกันไม่ให้ผู้ไม่หวังดีดักฟังสัญญาณกลางอากาศได้โดยไม่ทำให้เสียงดีเลย์
* **การดูสตรีมมิ่งและท่องเว็บ (HTTPS / TLS 1.3):** เวลาเราดูวิดีโอ YouTube หรือเข้าเว็บไซต์ผ่านเบราว์เซอร์บนมือถือ แอปพลิเคชันมักใช้อัลกอริทึม **ChaCha20** (ซึ่งเป็น Stream Cipher สมัยใหม่) เพื่อเข้ารหัสข้อมูลที่รับ-ส่งระหว่างมือถือกับเซิร์ฟเวอร์ เพราะทำงานได้เร็วและประหยัดแบตเตอรี่บนอุปกรณ์พกพา

### ในชีวิตการทำงาน (สาย IT / Cybersecurity):
* **การเชื่อมต่อ VPN และ SSH:** ในการทำงานสาย IT หรือ Network Engineer เมื่อต้องรีโมตเข้าไปจัดการเซิร์ฟเวอร์ของบริษัทผ่าน SSH หรือเชื่อมต่อระบบเครือข่ายองค์กรผ่าน WireGuard VPN ระบบจะใช้ **ChaCha20-Poly1305** ในการเข้ารหัสทราฟฟิกข้อมูลทั้งหมดที่วิ่งผ่านอินเทอร์เน็ต เพื่อรักษาความลับของข้อมูลบริษัทด้วยความเร็วสูงและมีความหน่วง (Latency) ต่ำ
