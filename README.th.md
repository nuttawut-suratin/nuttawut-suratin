[English](./README.md) | [ภาษาไทย](./README.th.md)

# สวัสดีครับ ผม ณัฐวุฒิ สุรทิน (บูม)

**Cloud & Applied AI Engineer · ผู้ก่อตั้ง [StudioFlow Cloud](https://studioflowcloud.com)** · [nuttawut.com](https://nuttawut.com)

อดีตช่างภาพ (**BOOM STUDIOs**) ที่ออกแบบและดูแลระบบ Serverless รวมถึง Workflow การพัฒนาซอฟต์แวร์ด้วย AI ผมออกแบบและเปิดใช้งาน **StudioFlow Cloud** (แพลตฟอร์ม SaaS หลายผลิตภัณฑ์) **เปิดตัวภายใน 2 เดือน และมียอดทราฟฟิกสูงสุดแตะ 685K requests/วัน** บน Cloudflare Workers 16 ตัว

โฟกัสหลักของผม: **Edge Caching, การปรับจูน Index/Query ฐานข้อมูล, การตรวจความปลอดภัยก่อน Deploy, Cloud FinOps และการตรวจสอบโค้ดที่ AI สร้างอย่างเป็นระบบ**

---

## ผลงานวิศวกรรมและกรณีศึกษา

บทวิเคราะห์และเครื่องมือแยกอิสระ (*ไม่มีโค้ดลับ คีย์ ยอดบิลจริง หรือข้อมูลลูกค้า*)

| โปรเจกต์ | ประเด็นหลัก | ผลลัพธ์ |
| :--- | :--- | :--- |
| **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** | CLI แบบไร้ dependency (MIT) สำหรับตรวจ Migration ของ D1 (`v1.1.0`) | ดักรูปแบบ SQL เสี่ยง ตรวจจำนวนแถวลดลง และตรวจคีย์แถว/คอลัมน์สำคัญที่ระบุ *(ไม่ตรวจแถวที่ไม่ได้ติดตาม หรือ uptime)* |
| **[01 · ลดการอ่าน D1 (`~98%`)](https://github.com/nuttawut-suratin/case-study-d1-98pct-read-reduction)** | Edge/KV Cache + Selective Index + แยกตาราง Hot/Cold | **2,292.4M → 46.5M** แถว/วัน (`-97.97%`)<br>**1,278 → 42** แถว/query (`-96.71%`) |
| **[02 · ลดต้นทุน GCP (`~50%` โดยประมาณ)](https://github.com/nuttawut-suratin/case-study-gcp-cost-optimization)** | ปรับ Ops Agent telemetry + ย้าย Cloud Run มา Tier 1 | **ดัชนี 100 → ~45** *(ประมาณการเฉพาะค่า GCP ต่อเดือน · ไม่มีดาวน์ไทม์ตามแผน)* |
| **[AI-to-Production Playbook](https://github.com/nuttawut-suratin/ai-to-production-playbook)** | บันทึกวิธีตรวจ SQL, Invariant และ Diff จาก AI | #01 ([TH](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.th.md) · [EN](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/01-three-lessons-shipping-commercial-ai-saas.md)) · #02 ([TH](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/02-why-row-count-checks-miss-silent-data-corruption.th.md) · [EN](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/02-why-row-count-checks-miss-silent-data-corruption.md)) · #03 ([TH](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/03-five-minute-ai-diff-review-six-red-flags.th.md) · [EN](https://github.com/nuttawut-suratin/ai-to-production-playbook/blob/main/articles/03-five-minute-ai-diff-review-six-red-flags.md)) |

---

## เทคโนโลยีและความเชี่ยวชาญหลัก

- **Edge & Serverless:** Cloudflare Workers, Pages, D1 (SQLite at the edge), R2, KV, Edge Caching
- **Cloud & FinOps:** Google Cloud Platform (Cloud Run, Compute Engine, Observability, Cost Control)
- **Applied AI & Engineering Discipline:** AI-First Development Workflows, Automated Safety Checks, Code Verification & Review
- **Reliability:** Additive Migrations, Row-Count Parity Checks, Multi-Product Isolation

---

## ติดต่อร่วมงาน

**เปิดรับงานประจำสาย Cloud & Applied AI Engineer** (ด้านระบบ Serverless, ความเสถียร, FinOps และ AI-enabled workflows) พร้อมเปิดรับ **AI Enablement / Coaching** และ **ที่ปรึกษาทางเทคนิค** เป็นทางเลือกรอง

- **เว็บไซต์พอร์ตโฟลิโอ & สอน AI:** [nuttawut.com](https://nuttawut.com)
- **แพลตฟอร์ม SaaS:** [studioflowcloud.com](https://studioflowcloud.com)

<sub>หมายเหตุ: ซอร์สโค้ดหลักของ StudioFlow Cloud ถูกเก็บเป็นส่วนตัวทั้งหมด พื้นที่สาธารณะนี้เผยแพร่เฉพาะเอกสารสถาปัตยกรรม ตัวอย่างสังเคราะห์ และเครื่องมือยูทิลิตี้ MIT แยกอิสระเท่านั้น</sub>
