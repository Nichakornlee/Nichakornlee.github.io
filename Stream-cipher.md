# Stream cipher

## คำนิยามจาก CISSP
_Stream Cipher: A symmetric key cipher where plaintext digits are combined with a pseudorandom cipher digit stream (keystream). In a stream cipher, each plaintext digit is encrypted one at a time with the corresponding digit of the keystream, to give a digit of the ciphertext stream._

## 2. นิยามจากแหล่งอื่นที่น่าเชื่อถือ (NIST CSRC Glossary)
_Stream Cipher: A symmetric encryption algorithm that operates on a continuous stream of data, typically encrypting one bit or one byte at a time by combining the plaintext with a pseudorandom keystream using an exclusive-OR (XOR) operation._

## 3. คำแปลด้วย GenAI (2 เครื่องมือ)

### เครื่องมือที่ 1: Gemini (Google)
_Stream Cipher คืออัลกอริทึมการเข้ารหัสแบบกุญแจสมมาตร (ใช้กุญแจเดียวกันในการเข้ารหัสและถอดรหัส) ที่นำข้อมูลปกติ (Plaintext) มารวมกับสายรหัสสุ่มเทียมที่เรียกว่า Keystream โดยในระบบ Stream Cipher ข้อมูลปกติแต่ละหลัก เช่น ทีละ 1 บิต หรือ 1 ไบต์ จะถูกเข้ารหัสทีละตัวตามลำดับร่วมกับหลักที่ตรงกันของ Keystream เพื่อสร้างออกมาเป็นสายข้อมูลที่ถูกเข้ารหัสแล้ว (Ciphertext)_

### เครื่องมือที่ 2: ChatGPT (OpenAI)
_Stream Cipher เป็นวิธีการเข้ารหัสข้อมูลแบบสมมาตรที่ทำงานกับข้อมูลที่ไหลเข้ามาอย่างต่อเนื่อง โดยทั่วไปจะทำการเข้ารหัสข้อมูลทีละ 1 บิต หรือทีละ 1 ไบต์ ด้วยการนำข้อมูลต้นฉบับ (Plaintext) มาผสมรวมกับชุดข้อมูลสุ่มเทียมที่เรียกว่า Keystream ผ่านการดำเนินการทางตรรกศาสตร์แบบ Exclusive-OR (XOR) เพื่อให้ได้ข้อมูลที่ถูกเข้ารหัสแล้วออกมาทีละส่วนอย่างรวดเร็ว_
