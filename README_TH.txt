CHANTO WORLD 2027 — Open World Life Simulator
V2.0 GAS Edition
===============================
พัฒนาด้วย Three.js r170 (0.170.0), JavaScript, HTML, CSS
เวอร์ชัน 1000 x 1000 ตารางหน่วย — Google Apps Script

1. เปิดเล่นทันที (Single Player)
--------------------------------
เปิด Index.html ด้วย Chrome / Edge / Firefox รุ่นใหม่
ไฟล์นี้ฝัง Three.js, CSS และ JavaScript ครบ ไม่ต้องดาวน์โหลด CDN หรือเปิดเซิร์ฟเวอร์
เกมมี Canvas 3D fallback ถ้าเครื่องไม่รองรับ WebGL
ข้อมูลเกมบันทึกใน localStorage เมื่อเบราว์เซอร์อนุญาต

2. ติดตั้ง Multiplayer ผ่าน Google Apps Script
-----------------------------------------------
1) ไปที่ https://script.google.com/ แล้วสร้าง New project
2) ตั้งชื่อ CHANTO WORLD 2027 V2.0 GAS
3) เปิด Code.gs ใน Apps Script ลบเนื้อหาตัวอย่างเดิม
   เปิดไฟล์ Code.gs ที่ส่งมอบด้วยโปรแกรมแก้ไขข้อความ แล้วคัดลอกโค้ดทั้งหมดไปวาง
4) กด + เลือก HTML ตั้งชื่อ Index (ระบบจะเติม .html ให้เอง)
   เปิด Index.html ที่ส่งมอบด้วยโปรแกรมแก้ไขข้อความ เช่น VS Code หรือ Notepad
   คัดลอกเนื้อหาทั้งหมดไปวางในไฟล์ Index.html ของ Apps Script แล้วบันทึก
   ไม่ต้องแยกไฟล์ Three.js หรือเพิ่ม CDN
5) (ไม่บังคับ) ที่ Project Settings เปิด Show "appsscript.json" manifest file in editor
   แล้วนำ appsscript.json ใน ZIP ไปแทน manifest หากต้องการใช้เขตเวลา Asia/Bangkok และ V8
6) กด Deploy > New deployment > เลือกประเภท Web app
7) Description: CHANTO WORLD 2027 V2.0 GAS
   Execute as: Me (เจ้าของโปรเจกต์)
   Who has access: เลือกเฉพาะผู้ที่ต้องการให้เข้าเล่นตามนโยบายบัญชี
   หากต้องการเล่นกับเพื่อนที่อยู่นอกองค์กร ต้องเลือกสิทธิ์ที่อนุญาตให้เพื่อนเปิด URL ได้
   ตัวเลือก Anyone/ผู้ใช้ที่มีบัญชี Google หรือเฉพาะองค์กรขึ้นอยู่กับบัญชีและนโยบายองค์กร
8) Deploy และอนุญาตสิทธิ์ตามหน้าจอ แล้วคัดลอก Web app URL ที่ลงท้ายด้วย /exec
9) เปิด URL /exec ใน Chrome หรือ Edge; ไม่ใช้ลิงก์ /dev เพื่อแชร์ให้ผู้เล่น
10) เข้าเมนู "ออนไลน์" > สร้างห้องใหม่ > ส่งรหัส 8 ตัวให้เพื่อน
    เพื่อนต้องเปิด URL /exec ของ deployment เดียวกันและกรอกรหัสห้องเดียวกัน
    เริ่มทดสอบ 2 เครื่อง/2 เบราว์เซอร์ก่อน จากนั้นเพิ่มจำนวนทีละน้อย

หมายเหตุ: ไม่ต้อง Run doGet จากหน้า Editor; ให้ทดสอบด้วย URL Web App หลัง Deploy
การแก้ไขโค้ดภายหลัง: Deploy > Manage deployments > Edit > New version > Deploy
ใช้ URL เดิมของ deployment เดิมเพื่อให้ผู้เล่นเข้าถึงโค้ดล่าสุด

3. นำไปฝังใน Google Sites (ทางเลือก)
--------------------------------------
โดยค่าเริ่มต้น เปิดจาก Web App URL โดยตรงเพื่อรักษาการป้องกันการฝังหน้า
หากเจตนาให้ฝัง Google Sites ให้เปลี่ยน ALLOW_EMBEDDING: false เป็น true ใน Code.gs
แล้วสร้าง deployment version ใหม่
ไปที่ Google Sites > Insert > Embed > นำ URL ที่ลงท้าย /exec ไปวาง
การเปิด ALLOW_EMBEDDING อนุญาตให้เว็บไซต์อื่นฝังหน้าเกมได้ด้วย จึงควรเปิดเฉพาะเมื่อจำเป็น
หาก iframe บล็อก fullscreen หรือ storage ให้เปิดเกมในแท็บใหม่โดยตรง

4. ระบบเกมที่มี
---------------
- โลก 1,000 x 1,000 หน่วย (1,000,000 ตารางหน่วย)
- สถานที่สำคัญ 14 แห่ง, NPC, การเดิน/วิ่ง/กระโดด/ขับรถ, ภาพกลางวัน/กลางคืน
- เมนูแผนที่, ภารกิจ, ธุรกิจ, บัญชี, บ้านและที่ดิน, โรงรถ, สร้างเมือง, Avatar
- 13 ภารกิจหลัก, 7 เควสต์เสริม, เควสต์ประจำวัน, 4 งานขนส่งสินค้า
- 6 ธุรกิจ, ราคาและอุปสงค์, วัตถุดิบและสต็อก, พนักงาน, อัปเกรด,
  รายได้/ค่าแรง/ค่าเช่า/ภาษีจำลอง, กำไรคาดการณ์, เงินฝาก/ถอน และบัญชีรายการ
- คอมพิวเตอร์ WASD/ลูกศร, Shift วิ่ง, Space กระโดด, E โต้ตอบ, M เปิดแผนที่
- มือถือมีจอยสติ๊กและปุ่มสัมผัส; ปรับคุณภาพภาพในเมนูตั้งค่า
- Instancing, spatial collision grid, Canvas fallback
- Multiplayer แบบห้อง, จำกัด 24 เซสชันที่ active ต่อห้องตามโค้ด
  ใช้รหัสห้อง + session token แบบสุ่ม; ไม่ใช่ระบบบัญชีเกม
  แชร์ตำแหน่ง, avatar, ยานพาหนะ, ข้อความสำเร็จรูป และแสดงผู้เล่นบนแผนที่
  อัปเดตประมาณ 4.5–5.5 วินาที + เวลาตอบกลับของ Apps Script; เคลื่อนที่ด้วย interpolation
  ไม่รับส่งข้อความอิสระ; ผู้เล่นที่ไม่ส่ง heartbeat จะหายจากห้องหลังประมาณ 45 วินาที

5. ข้อจำกัดและคำแนะนำ
-----------------------
- Google Apps Script Edition ใช้ CacheService และ LockService สำหรับสถานะห้อง
  จึงไม่ต้องสร้าง Spreadsheet, D1 หรือซื้อบริการเสริม
  Cache อาจถูกล้างก่อนครบ TTL; ผู้เล่นจะกลับมาปรากฏเมื่อส่ง heartbeat รอบถัดไป
- ไม่ใช่ WebSocket / MMO server; จำนวน 24 คือเพดานที่กำหนดในโปรแกรม ไม่ใช่ผลรับรองโหลด
  แนะนำทดสอบเริ่ม 2–5 คน และวัดความหน่วงก่อนเพิ่มเป็นกลุ่มใหญ่
  Service quotas และ concurrent execution limits ของ Apps Script อาจจำกัด Multiplayer
  หากมีผู้เล่นมากหรือจำเป็นต้องซิงค์ถี่ควรย้ายไป server real-time โดยเฉพาะ
- เงินและความก้าวหน้า ธุรกิจ บ้าน ที่ดิน และวัตถุของผู้เล่นเป็นข้อมูลในเครื่อง
  ไม่ใช่เศรษฐกิจกลางแบบ server-authoritative และไม่สามารถเทรดเงินจริงได้
- localStorage อาจไม่ทำงานเมื่อ browser ปิดการจัดเก็บข้อมูล หรือถ้าเปิดผ่าน iframe
  ข้อมูลในเว็บไซต์เดิมจะไม่ย้ายมายัง URL Apps Script ใหม่โดยอัตโนมัติ
- ใช้ตัวละครและชื่อเล่นที่เหมาะสม ไม่ใส่ข้อมูลส่วนบุคคลในชื่อผู้เล่น
- โค้ดผ่านการทดสอบด้วย Node.js, mock HTML DOM/Canvas และ mock Apps Script
  ทดสอบสองเซสชัน ห้องแยก เพดานห้อง TTL การตรวจข้อมูล และการเข้าออกห้อง
  ยังไม่ได้ Deploy บนบัญชี Google ของผู้ใช้ และยังไม่ได้ทดสอบโหลด 24 เครื่องจริง

6. ไฟล์และการพัฒนาต่อ
-----------------------
Index.html       — ไฟล์เดี่ยวพร้อมเล่น + HTML Service
Code.gs          — Web App / Multiplayer API
appsscript.json  — Manifest (ไม่บังคับ)
README_TH.txt    — คู่มือนี้
source/web/index.html         — โครงสร้างหน้าจอ
source/web/style.css          — CSS
source/web/game.js            — ระบบชั้นเกม 3D และ Multiplayer bridge
source/web/economy.js         — โมเดลธุรกิจและเศรษฐกิจ
source/web/software.js        — Canvas 3D fallback
source/web/three.module.min.js — Three.js r170 แบบ bundled
source/web/THREE-LICENSE.txt   — MIT license ของ Three.js
source/build_index.mjs       — สร้าง Index.html ที่รวมทุกไฟล์ (ไม่ต้องลง npm)
tests/test_gas.mjs            — ทดสอบ API โดย mock Apps Script services
tests/test_index.mjs          — ทดสอบการโหลด HTML bundle และ bridge

แก้ไขซอร์สใน source/web แล้วใช้ Node.js 20 ขึ้นไป:
  node source/build_index.mjs
  node tests/test_gas.mjs
  node tests/test_index.mjs
จากนั้นนำ Index.html และ Code.gs ที่อัปเดตไปแทนใน Apps Script
ไฟล์ภายใน source/web ไม่ต้องนำไปสร้างใน Apps Script เพราะรวมไว้ใน Index.html แล้ว

เอกสาร Google สำหรับอ้างอิง:
https://developers.google.com/apps-script/guides/html/communication
https://developers.google.com/apps-script/guides/web
https://developers.google.com/apps-script/reference/cache/cache-service
https://developers.google.com/apps-script/guides/services/quotas
