[English](./README.md) | [ภาษาไทย](./README.th.md)

# สวัสดีครับ ผม ณัฐวุฒิ สุรทิน (บูม)

**System Builder, AI Educator & ผู้ก่อตั้ง [StudioFlow Cloud](https://studioflowcloud.com)** · [nuttawut.com](https://nuttawut.com)

เริ่มต้นจากเส้นทางช่างภาพ (**BOOM STUDIOs**) สู่การสร้างแพลตฟอร์ม SaaS หลายผลิตภัณฑ์ (**StudioFlow Cloud**) ครบทั้งเว็บ API และโครงสร้าง Cloud ตั้งแต่ศูนย์จนใช้งานจริงภายใน **2 เดือน** ด้วยกระบวนการทำงานแบบ **AI-first Engineering Workflow**

โฟกัสหลักของผมคือวิศวกรรมระบบ Serverless ที่ใช้งานได้จริงและคุมต้นทุนได้: **Edge Caching, การลดภาระการอ่าน/ขนาดฐานข้อมูล, Zero-Data-Loss Migration, การคุมค่าใช้จ่าย Cloud และการประยุกต์ใช้ AI ในโปรดักชัน**

---

## ผลงานสเกลจริงบน Production

| รายการ | ตัวเลขจริง |
| :--- | :--- |
| **ชุดผลิตภัณฑ์** | SaaS หลายผลิตภัณฑ์ (**Gallery · QR Live · NAS · Booking · StoryFrame · Wish**) |
| **สตูดิโอที่รองรับ** | **464+** ราย |
| **อัลบั้มระดับ PRO** | **1,700+** อัลบั้ม |
| **การใช้งานจริง** | ยอดเข้าชม **150K+** · ยอดดาวน์โหลด **312K+** |
| **โหลดสูงสุด (Peak)** | **685K** requests / วัน |
| **ความเสถียร** | **0 errors** บน Cloudflare Workers **16/16** ตัว |

---

## กรณีศึกษาทางวิศวกรรม (Engineering Case Studies)

บทวิเคราะห์สถาปัตยกรรมพร้อมตัวเลขเปรียบเทียบก่อน–หลังและแผนภาพ (*ไม่มีโค้ดลับ คีย์ หรือข้อมูลลูกค้าจริง*)

| กรณีศึกษา | ปัญหา → แนวทางแก้ | ผลลัพธ์ที่วัดได้จริง |
| :--- | :--- | :--- |
| **[01 · ลดการอ่าน D1 ลง -98%](https://github.com/nuttawut-suratin/case-study-d1-98pct-read-reduction)** | Hot read path กวาดตารางใหญ่ซ้ำทุกคำขอ → วาง Cache หลายชั้น + แยกตาราง Hot/Cold | **2,292.4M → 46.5M** แถว/วัน (`-98.0%`)<br>**1,278 → 42** แถว/query (`-96.7%`) |
| **[02 · ลดต้นทุน Google Cloud ~50%](https://github.com/nuttawut-suratin/case-study-gcp-cost-optimization)** | ค่า Cloud รายเดือนบวมโดยไม่จำเป็น → จับต้นตอ Ops Agent + ย้าย Cloud Run มา Tier 1 | **฿2,324 → ~฿1,050 / เดือน** (`~50%`) |

<sub>**ตัวเลขงานวิศวกรรมภายในเพิ่มเติม *(สงวนรายละเอียดสถาปัตยกรรมเป็นความลับ)*:** ย้ายดัชนีไบนารีขนาดใหญ่จาก SQLite/D1 ขึ้น R2 (**1.36 GB** ปลอดภัยแบบ Zero Data Loss; ลดขนาด DB **1,482 MB → 124 MB**, `-91.6%`) · Controlled Parallel Batching สำหรับอ่านข้อมูลซ้อนผ่าน Cloud Storage API (**9.85s → 3.26s**, เร็วขึ้น **3.0×** กับ **2,418 รายการ / 14 โฟลเดอร์ย่อย**)</sub>

---

## เทคโนโลยีและความเชี่ยวชาญหลัก

- **Edge & Serverless:** Cloudflare Workers, Pages, D1, R2, KV, Edge Caching
- **Cloud & Compute:** Google Cloud Platform (Cloud Run, Compute Engine, Monitoring & FinOps)
- **AI & Verification:** ระบบและเวิร์กโฟลว์ AI เชิงประยุกต์, ระบบตรวจสอบการชำระเงินอัตโนมัติ, AI-first Development Workflow
- **Data Safety & Reliability:** Zero-Data-Loss Architecture, Additive Migrations, Pre/Post-Deploy Safety Gates

---

## เครื่องมือ Open-Source (Clean-Room · MIT)

- **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** — CLI แบบไร้ dependency สำหรับตรวจความปลอดภัยก่อน/หลัง Deploy Cloudflare D1 บล็อกคำสั่ง SQL ที่เสี่ยงทำข้อมูลหายใน Workflow แบบ AI-assisted
- `d1-row-budget-audit` *(วางแผนไว้)* — เครื่องมือเช็ก query plan และงบ `rows_read` เพื่อดัก full-table scan
- `gcp-cloudrun-cost-audit` *(วางแผนไว้)* — สคริปต์ Read-Only ตรวจจุดรั่วค่าใช้จ่าย Google Cloud

---

## บทความ & บันทึกจาก Production

- **[01 · จากช่างภาพสู่ผู้สร้าง SaaS ด้วย AI: 3 บทเรียนทำให้ระบบใช้งานจริงได้ไม่พัง](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.th.md)** *(English: [Read here](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.md))* — สรุป 3 บทเรียนเรื่อง Zero Data Loss, ลด D1 Read `-98%`, และคุมต้นทุน GCP `~50%`

---

## ติดต่อร่วมงาน & ที่ปรึกษา

เปิดรับโอกาส **งานประจำสาย Tech / Applied AI**, **AI Coaching / Enablement ในองค์กร**, และ **งานที่ปรึกษาทางเทคนิค (Technical Consulting)** ด้านการปรับจูนประสิทธิภาพและลดต้นทุน Cloudflare Workers/D1, การออกแบบระบบ SaaS แบบ Serverless, GCP FinOps และการวาง Workflow สร้างผลิตภัณฑ์ด้วย AI

- **เว็บไซต์พอร์ตโฟลิโอ & สอน AI:** [nuttawut.com](https://nuttawut.com)
- **แพลตฟอร์ม SaaS:** [studioflowcloud.com](https://studioflowcloud.com)

<sub>หมายเหตุ: ซอร์สโค้ดหลักของ StudioFlow Cloud ถูกเก็บเป็นส่วนตัวทั้งหมด พื้นที่สาธารณะนี้เผยแพร่เฉพาะเอกสารสถาปัตยกรรม กรณีศึกษา และเครื่องมือยูทิลิตี้แยกอิสระที่ปลอดภัยเท่านั้น</sub>
