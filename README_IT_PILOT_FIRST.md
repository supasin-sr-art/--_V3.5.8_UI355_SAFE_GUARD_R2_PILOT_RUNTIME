# BLACKWOLF_V3.5.8_UI355_SAFE_GUARD_R2_PILOT

สถานะ: Pilot / UAT สำหรับใช้งานจำกัดกลุ่ม 3-4 คนก่อนส่ง Production

## วิธีเปิดใช้งาน
1. แตก ZIP ในโฟลเดอร์ภายในเครื่องบริษัท
2. ดับเบิลคลิก `START_LOCAL_WEB.bat`
3. ระบบจะเปิดผ่าน `http://127.0.0.1:<port>` เฉพาะเครื่องผู้ใช้
4. Login ด้วยรหัสที่ผู้สร้างอนุมัติ
5. Upload ไฟล์ Required ให้ครบ แล้วกด `ตรวจสอบไฟล์`
6. กด `Run & Create 2 Excel Files`
7. ดาวน์โหลดผลลัพธ์และเก็บเองทุกวัน

## Safe Guard R2 ที่เพิ่มแล้ว
- เพิ่มปุ่ม `Cancel Run` บนหน้า Run
- เพิ่ม `Restart Worker` ใน Settings
- เพิ่ม `Export Diagnostic Package` ใน Settings
- เพิ่ม `Worker Detail` และ `Capacity/RAM` ใน Settings
- ย้าย Preflight/Progress ออกนอก Results hidden container เพื่อให้เห็นระหว่างตรวจไฟล์/รันงาน
- จำกัดข้อความ LINE Support: ส่งเฉพาะ Error Code หรือ Screenshot ที่ปิดข้อมูลแล้ว ห้ามส่งไฟล์จริงหรือข้อมูลลูกค้า
- Runtime package ไม่รวม Excel Finalizer PowerShell และไม่รวม developer backup/builder files
- `START_LOCAL_WEB.bat` ไม่ใช้ PowerShell ใน readiness check แล้ว ใช้ Python socket check แทน

## ข้อจำกัดสำคัญ
- Login เป็น local access gate ไม่ใช่ SSO/AD enterprise authentication
- ข้อมูล Run History เก็บใน IndexedDB ภายใน Browser ชั่วคราว ควรดาวน์โหลดไฟล์ผลลัพธ์ทุกวัน
- ห้ามใช้กับ Public GitHub Pages หากมีข้อมูลจริงหรือ access profile จริง
- Full UAT ต้องทดสอบด้วยไฟล์งานจริงหรือ sanitized sample ก่อน Production

## นโยบาย LINE Support
ใช้เฉพาะแจ้ง Error Code เช่น `BW-WORKER-003` หรือ screenshot ที่ปิดข้อมูลแล้วเท่านั้น
ห้ามส่งชื่อ, เลขบัตร, เลข passport, ไฟล์ Excel จริง, หรือข้อมูลลูกค้า/แรงงานต่างด้าวลง LINE
