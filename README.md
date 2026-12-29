# EduPresent

ช่องทางดาวน์โหลดตัวติดตั้ง Stable สำหรับ Windows และฟีดอัปเดตอย่างเป็นทางการของ EduPresent

| รายการ | สถานะ |
|---|---|
| รุ่นล่าสุด | [0.19.4](https://github.com/kackker/EduPresent-downloads/releases/tag/v0.19.4) |
| ระบบปฏิบัติการ | Windows x64 |
| ตัวติดตั้ง | MSI |

## ดาวน์โหลด

[ดาวน์โหลด EduPresent 0.19.4 สำหรับ Windows x64](https://github.com/kackker/EduPresent-downloads/releases/download/v0.19.4/EduPresent-0.19.4-windows-x64.msi)

หน้า [Releases](https://github.com/kackker/EduPresent-downloads/releases) มีไฟล์ MSI, SHA256SUMS.txt และ RELEASE_NOTES.md สำหรับแต่ละรุ่น

## ตรวจสอบและติดตั้ง

1. ดาวน์โหลด MSI และ SHA256SUMS.txt จาก Release เดียวกัน
2. เปิด PowerShell ในโฟลเดอร์ที่ดาวน์โหลด แล้วใช้คำสั่งต่อไปนี้

   `powershell
   Get-FileHash .\EduPresent-0.19.4-windows-x64.msi -Algorithm SHA256
   `

3. เปรียบเทียบกับ SHA-256 ในไฟล์รายการตรวจสอบ
4. เปิด MSI และเลือกติดตั้งเฉพาะบัญชีนี้หรือทุกคนในเครื่อง

SHA-256 ของรุ่น 0.19.4 คือ FF2AF8181A174F4EF0D2849C3BBDC44BCC6765B9588E2F4067754BCC4477D611

ตัวติดตั้งรุ่นนี้ยังไม่ได้ลงนามดิจิทัล Windows อาจแสดงคำเตือนผู้เผยแพร่ที่ไม่รู้จัก โปรดตรวจแหล่งดาวน์โหลดและแฮชก่อนดำเนินการ

## อัปเดตในแอป

EduPresent Stable ตรวจรุ่นใหม่จาก Releases ของรีโพนี้ และแสดงผลตรวจพร้อมตัวเลือกที่เกี่ยวข้อง รุ่น Nightly รับการอัปเดตผ่าน EduLauncher

ซอร์สโค้ดเก็บในรีโพส่วนตัวแยกต่างหาก รีโพนี้มีเฉพาะช่องทางดาวน์โหลดสาธารณะ