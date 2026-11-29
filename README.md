# ทริปทะเล 2027 🏖️ (Group Beach Trip WebApp)

เว็บไซต์สำหรับกลุ่มเพื่อนเพื่อเตรียมตัวและวางแผนทริปเที่ยวทะเลเกาะล้าน พร้อมระบบบันทึกแผนการเดินทาง ข้อมูลสถานที่ท่องเที่ยว พยากรณ์อากาศ และระบบจัดการการเงินกลุ่มแบบครบวงจร

---

## 🌟 ฟังก์ชันหลัก

1. **Dashboard & Countdown:**
   * นับถอยหลังสู่วันเดินทาง
   * สรุปยอดเงินกองกลาง ค่าใช้จ่ายรวม และหนี้คงค้าง
   * สรุปสถานะการเงินส่วนบุคคลของสมาชิกที่เข้าสู่ระบบ
   * การ์ดสถานที่ท่องเที่ยวและที่พักแนะนำ
   * สรุปพยากรณ์อากาศเกาะล้านแบบย่อ

2. **แผนการเดินทาง (Itinerary):**
   * แสดงกิจกรรมแยกตามวัน (5 วัน) จาก `plan.json`
   * บอกเวลาเริ่มต้น-สิ้นสุด รายละเอียดกิจกรรม ค่าใช้จ่ายโดยประมาณ
   * ปุ่มเปิดตำแหน่งบน Google Maps โดยตรง

3. **สถานที่สำคัญ (Places):**
   * ข้อมูลสถานที่ท่องเที่ยวหลัก (เกาะล้าน), ที่พักแนะนำ (ชลิตา กู๊ดวิว), และจุดต่อรถ/เรือ
   * แยกหมวดหมู่ ค้นหา และดูรูปภาพประกอบ

4. **พยากรณ์อากาศ (Weather):**
   * เชื่อมต่อข้อมูลสภาพอากาศจาก **Open-Meteo API** (พยากรณ์ล่วงหน้า 14 วัน)
   * แสดงอุณหภูมิสูงสุด-ต่ำสุด โอกาสเกิดฝน ปริมาณฝน และสภาพท้องฟ้า

5. **ระบบการเงินกลุ่ม (Finance Hub):**
   * **Finance Overview:** กราฟแท่งสรุปค่าใช้จ่ายแยกตามหมวดหมู่ และสัดส่วนยอดสำรองจ่ายรายบุคคล
   * **Central Fund (เงินกองกลาง):** สมาชิกเติมเงินกองกลางพร้อมแนบสลิปผ่าน Supabase Storage (Private)
   * **Record Expenses (สำรองจ่าย):** สมาชิกบันทึกค่าใช้จ่ายสำรองจ่าย พร้อมแนบสลิปหรือระบุคำอธิบาย
   * **Expense Split (หารค่าใช้จ่าย):** เลือกระบุผู้ร่วมหาร ระบบปัดเศษขึ้นเป็นจำนวนเต็มบาทให้ผู้จ่ายตามกติกา
   * **Debt List & Repayment (รายการหนี้และชำระเงิน):** รวมยอดหนี้คู่เดียวกันเป็นก้อนเดียว ชำระเต็มยอดพร้อมแนบสลิปโอนเงิน ยอดอัปเดตแบบ Atomic Transaction
   * **Void Policy & Audit Logs:** นโยบายยกเลิกรายการโดยไม่ลบประวัติ พร้อมบันทึกทุกความเคลื่อนไหวลงในตาราง `audit_logs`

6. **ระบบการแจ้งเตือน (Notifications):**
   * แจ้งเตือนเมื่อมีเพื่อนเติมเงินกองกลาง, บันทึกค่าใช้จ่าย, หารค่าใช้จ่าย หรือชำระหนี้

---

## 🛠️ เทคโนโลยีที่ใช้

* **Frontend:** HTML5, CSS3 (Glassmorphism Design System ตาม `style-guide.md`), Vanilla JavaScript, Lucide Outline Icons, Google Fonts (IBM Plex Sans Thai)
* **Backend:** Node.js บน Netlify Serverless Functions
* **Database:** YugabyteDB Cloud (PostgreSQL Compatible)
* **Storage:** Supabase Storage (Private Bucket: `payment-slips`)
* **Weather API:** Open-Meteo API

---

## 🚀 การติดตั้งและรันในเครื่อง (Local Development)

โปรเจกต์นี้มี Node.js v20 LTS แบบ Portable พร้อมใช้งานในตัว:

```bash
# 1. ติดตั้ง Dependencies (ทำครั้งแรก)
npm install

# 2. รัน Local Development Server
npm start
# หรือ
npm run dev
```

เปิดเบราว์เซอร์ไปที่: `http://localhost:8888`

* **รหัสผ่านกลาง (Shared Password):** กำหนดไว้ในตัวแปร `SHARED_PASSWORD` ใน `.env`

---

## 📋 บันทึกการแก้ไข (Changelog)

### Branch: `nxpze/fix/glass-dentisity` (Liquid Glass สไตล์ Apple ใสแทบเป็น 0%)
1. **ปรับความใสกระจกแบบ Apple Liquid Glass (ใสแทบเป็น 0%):**
   - ปรับ `--glass-bg` ให้เป็นไฮไลท์แสงเงาบางเฉียบระดับ **1%–6%** (เฉลี่ย ~3% แทบใสสนิท) ทั้งในโหมดสว่างและโหมดมืด
   - เพิ่มการหักเหแสงที่ขอบกระจก (`--glass-highlight` ทั้งขอบบนและขอบล่าง) และปรับ `backdrop-filter: blur(18px) saturate(190%) brightness(1.03)` เพื่อให้เบลอพื้นหลังอย่างนุ่มนวลและขับสีสันรอบข้างออกมาคล้ายหยดน้ำ/กระจกเหลวของ Apple
   - ลดความทึบของ Overlay พื้นหลังทะเล (`--bg-overlay-light`, `--bg-overlay-dark`) เพื่อให้เห็นภาพทะเลด้านหลังได้ชัดเจนยิ่งขึ้น

2. **รักษาความอ่านง่าย (Readability) บนกระจกใส:**
   - ปรับสีตัวอักษรหลักและตัวอักษรรอง (`--color-text`, `--color-text-muted`) ให้คมชัดขึ้น
   - เพิ่ม `--glass-text-shadow` อ่อนๆ เฉพาะข้อความบนกระจก (และปิดเงาในปุ่ม/Badge/ช่องกรอกข้อมูล) เพื่อให้ตัวอักษรอ่านง่ายบนทุกพื้นหลังโดยไม่ต้องพึ่งสีขาวทึบ

3. **ผสานองค์ประกอบรอบข้างให้กลมกลืน (Seamless Blending):**
   - ปรับการ์ดนับถอยหลังหน้าแรก (`.hero-glass-card`), กรอบอากาศ (`.weather-mini-glass`), ปุ่ม `.icon-btn`, `.btn-secondary`, `.tab-btn`, ช่องกรอกข้อมูล และ `.modal-content` ให้ใช้ความโปร่งแสงแบบ Liquid Glass เบลอกลมกลืนเป็นเนื้อเดียวกันทั้งหน้าเว็บ

### Branch: `fixed-layout-1` (การปรับปรุง UI/UX, เลย์เอาต์ และพื้นหลัง)
1. **แก้ปัญหาช่องเลือกวันเริ่มต้นและวันสิ้นสุดทริปทับกัน / ล้นขอบบนมือถือ:**
   - **ปัญหาเดิม:** ใช้ `grid-template-columns: 1fr 1fr;` แบบ inline ทำให้บนหน้าจอมือถือ (โดยเฉพาะ iOS Safari) ช่องป้อนวันที่ซึ่งมี minimum width ภายในของเบราว์เซอร์ล้นทะลุออกนอกการ์ดและเกยทับกัน
   - **การแก้ไข:** 
     - สร้างคลาส `.trip-dates-grid` และ `.trip-date-group` แบบ Mobile-first Responsive
     - บนมือถือ (< 520px): แสดงผลเรียงแนวตั้ง (1 Column) เต็มความกว้างการ์ด พร้อมไอคอนปฏิทิน (`calendar`, `calendar-check`) และ Label ชัดเจน กดเลือกง่าย ไม่ทับ ไม่ล้น
     - บนจอแท็บเล็ต/เดสก์ท็อป (≥ 520px): จัดวางแบบ 2 คอลัมน์สมมาตร พร้อมกำหนด `min-width: 0;`, `box-sizing: border-box;` ป้องกันการ overflow
     - เพิ่มสไตล์ `.trip-date-input` และ `-webkit-appearance: none;` เพื่อให้แสดงผลเนียนตาบนทุกระบบปฏิบัติการ

2. **ลดความหนาแน่นของกระจก (Glassmorphism) เหลือ 15%:**
   - ปรับตัวแปร `--glass-bg` จาก `rgba(..., 0.30)` (30%) ให้เหลือเพียง `rgba(..., 0.15)` (15%) ทั้งใน Light mode (`rgba(255, 255, 255, 0.15)`) และ Dark mode (`rgba(17, 48, 61, 0.15)`)
   - ปรับความหนาแน่นของขอบกระจก `--glass-border`, ไฮไลท์ `--glass-highlight` และ `--glass-bg-strong` ให้โปร่งใสและกลมกลืนกับระดับ 15% อย่างลงตัว มองเห็นภาพพื้นหลังด้านหลังได้ชัดเจนขึ้น

3. **แก้ไขภาพพื้นหลังทะเลให้อยู่นิ่งอยู่กับที่ (Stationary Fixed Background):**
   - **ปัญหาเดิม:** การใช้ `background-attachment: fixed` บน `body` มีปัญหากับ iOS Safari และเบราว์เซอร์มือถือ ทำให้ภาพพื้นหลังขยับ เลื่อนตามหน้า หรือกระตุกตามการ scroll
   - **การแก้ไข:**
     - เพิ่มเลเยอร์เฉพาะ `<div id="sea-bg-fixed" class="sea-bg-fixed"></div>` ใน `index.html`
     - กำหนด CSS ให้เป็น `position: fixed; inset: 0; z-index: -10;` พร้อม GPU Acceleration `transform: translateZ(0);`
     - ภาพพื้นหลังทะเลจะหยุดนิ่งกับที่ 100% ไม่เลื่อนตามการปัดหน้าจอ
     - เมื่อผู้ใช้เลื่อนหน้าเว็บ การ์ดกระจกฝ้า (`.glass`) จะเคลื่อนผ่านภาพทะเลและเบลอภาพพื้นหลังตรงจุดที่มันเคลื่อนที่ผ่านแบบไดนามิกอย่างสวยงามสมบูรณ์แบบ

---

## ☁️ การนำขึ้นใช้งานจริงบน Netlify (Deployment)

1. ทำการ Push โค้ดขึ้น GitHub Repository
2. เข้าสู่ [Netlify Dashboard](https://app.netlify.com) แล้วเลือก **Add new site > Import an existing project**
3. เลือก Repository นี้ โดย Netlify จะอ่านการตั้งค่าจาก [netlify.toml](file:///Users/nxpze/Documents/GitHub/sea_webapp/netlify.toml) อัตโนมัติ:
   * **Publish directory:** `src`
   * **Functions directory:** `netlify/functions`
4. ตั้งค่า **Environment Variables** ใน Netlify (Site settings > Environment variables):
   * `DB_URL`
   * `SUPA_URL`
   * `SUPA_PUBLISHABLE_KEY`
   * `SUPA_SECRET_KEY`
   * `SHARED_PASSWORD`
   * `SESSION_SECRET`
5. คลิก **Deploy Site** เพื่อเปิดใช้งานผ่าน Public URL
