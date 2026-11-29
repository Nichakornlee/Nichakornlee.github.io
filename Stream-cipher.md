# Stream cipher
>การเข้ารหัสแบบ Symmetric - Key Cryptography

## คำนิยามจาก CISSP
 _Stream Cipher: A symmetric key cipher where plaintext digits are combined with a pseudorandom cipher digit stream (keystream). In a stream cipher, each plaintext digit is encrypted one at a time with the corresponding digit of the keystream, to give a digit of the ciphertext stream._
[ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)

## นิยามจากแหล่งอื่นที่น่าเชื่อถือ (NIST CSRC Glossary)
 _Stream Cipher: A symmetric encryption algorithm that operates on a continuous stream of data, typically encrypting one bit or one byte at a time by combining the plaintext with a pseudorandom keystream using an exclusive-OR (XOR) operation._
[National Institute of Standards and Technology (NIST) - CSRC Glossary](https://csrc.nist.gov/glossary)

## คำแปลด้วย GenAI (2 เครื่องมือ)

### เครื่องมือที่ 1: Gemini (Google)
 _Stream Cipher คืออัลกอริทึมการเข้ารหัสแบบกุญแจสมมาตร (ใช้กุญแจเดียวกันในการเข้ารหัสและถอดรหัส) ที่นำข้อมูลปกติ (Plaintext) มารวมกับสายรหัสสุ่มเทียมที่เรียกว่า Keystream โดยในระบบ Stream Cipher ข้อมูลปกติแต่ละหลัก เช่น ทีละ 1 บิต หรือ 1 ไบต์ จะถูกเข้ารหัสทีละตัวตามลำดับร่วมกับหลักที่ตรงกันของ Keystream เพื่อสร้างออกมาเป็นสายข้อมูลที่ถูกเข้ารหัสแล้ว (Ciphertext)_

### เครื่องมือที่ 2: ChatGPT (OpenAI)
 _Stream Cipher เป็นวิธีการเข้ารหัสข้อมูลแบบสมมาตรที่ทำงานกับข้อมูลที่ไหลเข้ามาอย่างต่อเนื่อง โดยทั่วไปจะทำการเข้ารหัสข้อมูลทีละ 1 บิต หรือทีละ 1 ไบต์ ด้วยการนำข้อมูลต้นฉบับ (Plaintext) มาผสมรวมกับชุดข้อมูลสุ่มเทียมที่เรียกว่า Keystream ผ่านการดำเนินการทางตรรกศาสตร์แบบ Exclusive-OR (XOR) เพื่อให้ได้ข้อมูลที่ถูกเข้ารหัสแล้วออกมาทีละส่วนอย่างรวดเร็ว_

## ตัวอย่างการนำไปใช้งานในโลกความเป็นจริง

### ในชีวิตประจำวัน (Daily Life)
* **การโทรศัพท์ผ่านเครือข่ายมือถือ (4G / 5G Voice Calls):** เมื่อเราโทรคุยโทรศัพท์ผ่านเครือข่ายมือถือ เสียงพูดของเราจะถูกแปลงเป็นข้อมูลดิจิทัลและส่งออกไปอย่างต่อเนื่องแบบเรียลไทม์ ระบบเครือข่ายจะใช้ Stream Cipher เช่น อัลกอริทึม **SNOW 3G** หรือ **ZUC** เพื่อเข้ารหัสเสียงพูดของเราทีละบิตทันที ป้องกันไม่ให้ผู้ไม่หวังดีดักฟังสัญญาณกลางอากาศได้ โดยไม่ทำให้เสียงดีเลย์หรือกระตุก
* **การเข้าเว็บไซต์และการดูวิดีโอสตรีมมิ่งบนสมาร์ทโฟน (HTTPS / TLS 1.3):** เวลาเราเปิดแอปพลิเคชันดูวิดีโอออนไลน์ เช่น YouTube, Netflix หรือเข้าเว็บไซต์ที่ขึ้นต้นด้วย `https://` บนมือถือ เบราว์เซอร์และแอปฯ มักเลือกใช้อัลกอริทึม **ChaCha20** ซึ่งเป็น Stream Cipher สมัยใหม่ ในการเข้ารหัสข้อมูลที่รับ-ส่งระหว่างมือถือกับเซิร์ฟเวอร์ เนื่องจากทำงานได้รวดเร็วมากและประหยัดพลังงานแบตเตอรี่บนอุปกรณ์พกพา

### ในชีวิตการทำงาน (Workplace / IT & Cybersecurity)
* **การเชื่อมต่อระบบเครือข่ายระยะไกล (VPN และ SSH):** ในการทำงานสาย IT Support, System Administrator หรือ Network
---  
<style>
  .markdown-body > h1:first-child { display: none; }
</style>

[กลับไปที่หน้าหลัก](./)


