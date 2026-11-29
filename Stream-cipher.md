# Stream cipher

## คำนิยามจาก CISSP
_Stream Cipher: A symmetric key cipher where plaintext digits are combined with a pseudorandom cipher digit stream (keystream). In a stream cipher, each plaintext digit is encrypted one at a time with the corresponding digit of the keystream, to give a digit of the ciphertext stream._

## 2. นิยามจากแหล่งอื่นที่น่าเชื่อถือ (NIST CSRC Glossary)
_Stream Cipher: A symmetric encryption algorithm that operates on a continuous stream of data, typically encrypting one bit or one byte at a time by combining the plaintext with a pseudorandom keystream using an exclusive-OR (XOR) operation._


## คำแปลจาก AI

### Claude
_OAuth (Open Authorization) คือมาตรฐานเปิดสำหรับการมอบสิทธิ์ ที่ให้แอปพลิเคชันภายนอกเข้าถึงข้อมูลหรือบริการของผู้ใช้ได้ตามขอบเขตที่ผู้ใช้อนุญาต ผ่าน access token แทนการเปิดเผยรหัสผ่าน_

### Chat GPT
_OAuth คือมาตรฐานที่ช่วยให้เราสามารถอนุญาตให้แอปพลิเคชันหนึ่งเข้าถึงข้อมูลหรือบริการของอีกแอปพลิเคชันหนึ่งได้อย่างปลอดภัย โดยผู้ใช้เป็นผู้กำหนดสิทธิ์ในการเข้าถึง_

## ตัวอย่างในโลกความเป็นจริง
1. **แอปนัดหมายอย่าง Zoom ขอเข้าถึง Google Calendar**
ตอนเชื่อมต่อบัญชี Google จะแสดงหน้าขออนุญาตขึ้นมา บอกว่าแอปจะดูและแก้ไขปฏิทินของเรา พอผู้ใช้งานกดอนุญาต แอปจะได้ access token ที่ใช้กับปฏิทินได้อย่างเดียว ไม่ได้รหัสผ่าน และเข้า Gmail หรือ Drive ไม่ได้

2. **แพลตฟอร์มสำหรับ deploy เว็บไซต์อย่าง Vercel เชื่อมต่อบัญชีด้วย GitHub**
นักพัฒนาทำการกดปุุ่มเชื่อมต่อบัญชี GitHub แล้ว GitHub จะถามคำถามว่าอนุญาตให้เข้าถึง repository ไหนได้บ้าง จะให้ทั้งหมดหรือเลือกเฉพาะบางตัวก็ได้ จากนั้นแพลตฟอร์มจะดึงโค้ดเราไป build และ deploy ให้อัตโนมัติ โดยไม่จำเป็นต้องรู้รหัสผ่าน GitHub ของเรา

## แหล่งข้อมูลอ้างอิง
- [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary#o)
- [Internet Engineering Task Force (IETF), RFC6749](https://datatracker.ietf.org/doc/html/rfc6749)
