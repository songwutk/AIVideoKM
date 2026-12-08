# Event Recap Pipeline & เปรียบเทียบ Video Editor MCP

แนวทางการทำวิดีโอ **สรุปเหตุการณ์ความยาวไม่เกิน 5 นาที** จากไฟล์ `.jpg` และ `.mp4` ปนกัน โดยเรียงลำดับตาม metadata เวลา เน้นฟุตเทจวิดีโอก่อน คัดตัดเฉพาะช่วงเหตุการณ์สำคัญ พร้อมการเปรียบเทียบ **Video Editor MCP** (`jub0t/Concat` vs `storytold/filmcraft` และคู่แข่งในตลาด)

| | |
|---|---|
| **แหล่งที่มา** | สรุปจากการวิเคราะห์ร่วมกันระหว่าง Antigravity + Gemini ([share.gemini.google/dlnvEZos8MXM](https://share.gemini.google/dlnvEZos8MXM)) และตรวจเอกสารจริงจาก repo `jub0t/Concat`, `storytold/filmcraft` และคู่แข่ง MCP |
| **วันที่สรุป** | 2026-12-09 |
| **โจทย์** | มีไฟล์ `.jpg` และ `.mp4` จากเหตุการณ์จริง ต้องการเรียงตามเวลาจาก metadata, เน้นภาพวิดีโอก่อน, ตัดคัดเฉพาะช่วงสำคัญ ความยาวรวมไม่เกิน 5 นาที (≤ 300 วินาที) |
| **เครื่องมือหลัก** | Python (`ffprobe` / `exiftool` / `PySceneDetect` / Whisper) + `edit_plan.json` + **Concat MCP** / **FilmCraft MCP** / ทางเลือกอื่น |

---

## 1. เปรียบเทียบตัวเต็ง: `jub0t/Concat` vs `storytold/filmcraft`

สำหรับโจทย์ **วิดีโอสรุปเหตุการณ์ ≤ 5 นาที** คำแนะนำหลักคือ **เลือก [`jub0t/Concat`](https://github.com/jub0t/Concat) เป็นตัวหลัก** เพราะชุดคำสั่ง MCP กระชับกว่า มีฟีเจอร์ตรงงานสรุปเหตุการณ์มากกว่า และรองรับการใช้งานบน Windows รวมถึงไฟล์ `.mp4` จากมือถือ/กล้องได้ลื่นกว่าในปัจจุบัน

| หัวข้อ | **`jub0t/Concat`** (`concat --mcp`) — *แนะนำ* | **`storytold/filmcraft`** (`filmcraft-cli mcp`) |
|---|---|---|
| **แนวทางโปรแกรม** | Open-source สไตล์ **CapCut** (Rust, offline 100%, เน้นตัดต่อไว) | Open-source NLE สไตล์ **Premiere Pro** (pure Rust, เน้นงานระดับโปร) |
| **ขนาดชุดคำสั่ง MCP** | กระชับ (~30–40 typed tools, หน่วยเวลาเป็นวินาทีตรงๆ) ลดโอกาส Agent เลือก tool พลาดและประหยัด token | ใหญ่มาก (650–700+ คำสั่งผ่าน `engine.execute`) คุมได้ละเอียดทุกจุด แต่กิน context เยอะกว่าถ้าไม่ทำ wrapper |
| **การให้ AI "เห็นภาพ"** | มี `preview_frame` ให้ Agent ดึงเฟรมออกมาดูเพื่อเช็กจังหวะตัดหรือตำแหน่งข้อความได้ | เน้นสั่งงานเชิงโครงสร้าง/คำสั่ง NLE ผ่าน CLI/MCP และ `ui.screenshot` |
| **ฟีเจอร์เด่นสำหรับสรุปงาน** | มี `clips_add_sequence`, `clip_trim`, `clip_stabilize`, Title/Sticker, Template และ **Whisper ซับไตเติล + Voice Isolation แบบ Offline** | เด่นเรื่อง Color Grading (32-bit float linear light), Audio Mixing มาตรฐาน EBU R128, Export ProRes/HEVC และ Timeline Interchange |
| **การทำงานร่วมกับ GUI** | **ยังไม่ Live** — ใช้ `concat.lock` (AI สร้าง/แก้แล้ว save → คนเปิดแก้ต่อใน GUI; Live mode อยู่ในแผน `#337`) | **รองรับ Live Mode** (`filmcraft-cli mcp` คุมหน้าต่างที่เปิดอยู่ให้เห็นสดๆ พร้อมกัน) + โหมด `--headless` |
| **ความพร้อมบน Windows & Codec** | ติดตั้งตัวเดียวจบ (`concat.exe --mcp`) รองรับฟุตเทจมือถือ/กล้องทั่วไปได้ดี *(ยังเป็น Beta v0.2.14)* | ต้องใช้ `filmcraft-cli` แยก; ใน `docs/gaps.md` ยังมีข้อจำกัดเรื่อง **Windows runtime (G9)** และ **10-bit / 4:2:2 / codec บางตัวตอน import (G3, G10)** เพราะเขียน codec เองด้วย pure Rust |
| **License** | AGPL-3.0 | MIT / Apache-2.0 |

### สรุปการเลือก
- **เลือก `jub0t/Concat`** เมื่อต้องการ **ได้งานเร็วบน Windows, ฟุตเทจ `.mp4` มาจากมือถือ/กล้องหลากหลาย, อยากให้ AI ช่วยเช็กเฟรมภาพ (`preview_frame`) / ทำซับ Whisper**, และเปิดไฟล์โปรเจกต์มาขยับจังหวะหรือใส่เพลงปิดท้ายใน GUI ได้ง่าย
- **เลือก `storytold/filmcraft`** เมื่อต้องการ **Live Mode ให้เห็น AI ตัดต่อสดๆ บนจอ**, ต้องการงานระดับโปร (เกรดสีละเอียด, มิกซ์เสียงหลายแทร็ก, Export ProRes) หรือใช้ License แบบ MIT/Apache-2.0 — โดยควรเช็กก่อนว่าไฟล์ `.mp4` ต้นทางเป็น H.264/AAC มาตรฐานที่ import ผ่านเรียบร้อย

---

## 2. แผนที่คู่แข่ง Video Editor MCP อื่นๆ (ปลายปี 2026)

นอกจาก `Concat` และ `FilmCraft` ยังมีคู่แข่งแบ่งเป็น **5 กลุ่ม** ตามลักษณะงาน:

| กลุ่ม / แนวทาง | ตัวอย่างโปรเจกต์เด่น | จุดเด่น | ข้อจำกัดสำหรับโจทย์สรุปเหตุการณ์ |
|---|---|---|---|
| **1. AI-Native Timeline + MCP** *(คู่แข่งตรง)* | [pireel/pireel](https://github.com/pireel/pireel), [VelornLabs/velorn](https://github.com/VelornLabs/velorn), [MakeMyClip/editor](https://github.com/MakeMyClip/editor) | มีหน้าจอ timeline + MCP ในตัว; `pireel` เด่นตัดคลิป+B-roll+export ไป Premiere/DaVinci; `MakeMyClip` เด่นตัดตาม transcript ด้วย `whisper.cpp`; `velorn` มี MCP 100+ tools + เชื่อม ComfyUI | คอมมูนิตี้และขนาดโปรเจกต์ยังเล็กกว่า Concat (ยกเว้น `OpenCut-app/OpenCut` ที่ใหญ่แต่เน้นเว็บ GUI มากกว่า MCP) |
| **2. Headless FFmpeg MCP** *(ไม่มี GUI)* | [KyaniteLabs/kinocut](https://github.com/KyaniteLabs/kinocut), `chandler767/mcp-video-editor` (Go), `Mnehmos/mnehmos.ffmpeg-llm.mcp` | เร็ว เบา เสถียรสุด รองรับทุก codec ที่ FFmpeg อ่านได้ มี tool แบบมีโครงสร้าง+guardrail ไม่ต้องให้ AI เดา flag ดิบ และรันบนเซิร์ฟเวอร์ได้ | ไม่มี GUI ให้คนเปิดมาลากขยับจังหวะตัดหรือแก้ข้อความด้วยมือทีหลัง |
| **3. CapCut / OpenCut Draft MCP** *(แก้ไฟล์ Draft)* | `JmsLdrn/capcut-mcp`, `capcutfor1month-oss/capcut-mcp-full`, `kenimo49/opencut-mcp` | ให้ AI สร้างโปรเจกต์แล้วเปิดใน **CapCut Desktop** มาแต่งเอฟเฟกต์/เพลง/Export ต่อได้ทันที | CapCut ไม่มี API ทางการ (แก้ `draft_content.json` ตรงๆ) เสี่ยงพังเมื่อ CapCut อัปเดต และสั่ง render อัตโนมัติยาก |
| **4. NLE Bridge MCP** *(โปรแกรมตัดต่อรุ่นใหญ่)* | DaVinci Resolve (`lordhoell/davinci-resolve-mcp`, `hiteshK03/davinci-resolve-mcp`), Kdenlive (`mhbxyz/kdenlive-mcp`, `D-Ogi/mcp-kdenlive`, `felixkarevo/kdenlive-mcp`), Premiere (`hetpatel-11/Adobe_Premiere_Pro_MCP`) | คุมโปรแกรมระดับโปรดักชันได้จริง; สาย Kdenlive เขียนไฟล์ `.kdenlive` (MLT XML) ตรงๆ หรือมีคำสั่งรวมอย่าง `build_timeline` และ `add_transitions_batch` | ตั้งค่าซับซ้อนกว่า (Resolve scripting API เต็มรูปแบบมักต้องใช้รุ่น Studio ที่เสียเงิน; บางตัวต้องเปิดโปรแกรมหลัก/D-Bus คู่กัน) |
| **5. Code-First & Timeline Interchange** *(ไม่ต้องพึ่ง MCP ตลอดทาง)* | **Remotion** (`remotion.dev/mcp` + Agent Skills), **OpenTimelineIO / `.fcpxml` / `.kdenlive`** | **Remotion** เป๊ะมากสำหรับงานที่มี Template/วันที่/กราฟิกตายตัว; ส่วนการเจน **`.fcpxml` / `.kdenlive`** จาก Python โยนเข้า **DaVinci Resolve (Free)** หรือ **Kdenlive** ได้เลยโดยไม่เปลือง token เรียก MCP ทีละคลิป | Remotion ไม่ใช่ NLE สำหรับลากขยับฟุตเทจดิบหลายสิบคลิป; สาย `.fcpxml` ต้องใช้ Python เขียนโครงสร้าง timeline เอง |

### สรุปเลือกตามแนวทางที่ชอบ
- **Hybrid AI + GUI จบในตัวเดียวบน Windows** → `jub0t/Concat` (หรือ `pireel/pireel` ถ้าเน้นตัดตามบทพูด + B-roll)
- **รันอัตโนมัติ 100% ไม่ยุ่ง GUI (เร็วและนิ่งสุด)** → `KyaniteLabs/kinocut` / `FFmpeg MCP` หรือ Python + FFmpeg ตรงๆ
- **AI ตัดหยาบ + คนเกลาต่อในโปรแกรมฟรีที่เสถียรระดับโปร** → Python สร้าง `.fcpxml` เข้า **DaVinci Resolve (Free)** หรือ `.kdenlive` เข้า **Kdenlive** (หรือลอง `CapCut MCP` / `Kdenlive MCP`)
- **เน้น Template กราฟิก/วันที่/Timeline สวยเป็นระบบ** → **Remotion**

---

## 3. สถาปัตยกรรม 2 ขั้นตอนสำหรับ Event Recap (≤ 5 นาที)

ไม่ว่าจะเลือก MCP ตัวไหน **ไม่ควรให้ Agent ใช้ MCP สแกนไฟล์ดิบทั้งโฟลเดอร์โดยตรง** เพราะจะช้าและเปลือง context/token มาก ควรแยกเป็น **2 ขั้นตอน**:

```text
โฟลเดอร์ฟุตเทจดิบ (.mp4 + .jpg ปนกัน)
   │
   ▼  Stage 1: Python Pre-processing (ffprobe + exiftool + PySceneDetect/Whisper)
      - Normalize timezone (แก้ปัญหา MP4 UTC vs JPG +07:00)
      - เรียงเวลาจริง + ให้น้ำหนัก MP4 เป็นโครงหลัก, JPG แทรกช่วงที่ไม่มีวิดีโอ
      - สกัด keyframe / scene / transcript ให้ AI คัดช่วง start–end รวม ≤ 300 วินาที
edit_plan.json
   │
   ▼  Stage 2: Assembly & Export (Concat MCP / FilmCraft MCP / FFmpeg / FCPXML)
      - project_create → media_import → clips_add_sequence / clip_trim
      - title_add → preview_frame เช็กภาพ → project_save / export_start
output.mp4 (≤ 5 นาที) + ไฟล์โปรเจกต์สำหรับเปิดเกลาใน GUI
```

### Stage 1: Pre-processing ด้วย Python → `edit_plan.json`

1. **อ่าน Metadata และแก้ปัญหา Timezone (จุดที่พลาดบ่อยที่สุด!)**
   - `.jpg`: อ่าน `EXIF:DateTimeOriginal` (มักบันทึกเป็นเวลาท้องถิ่น `+07:00`)
   - `.mp4`: อ่าน `creation_time` จาก `ffprobe` หรือ `QuickTime:CreateDate` / `com.apple.quicktime.creationdate` จาก `exiftool` (มือถือจำนวนมากบันทึกเป็น **UTC**)
   - **ต้องแปลงทุกไฟล์ให้อยู่ใน Timezone เดียวกัน (`+07:00`) ก่อนเรียงลำดับ** ไม่งั้นภาพนิ่งกับวิดีโอจะกระโดดข้ามกัน 7 ชั่วโมง
   - หากไฟล์ไหนไม่มี EXIF/creation_time (เช่น ภาพที่แต่งผ่านแอปหรือโหลดจาก LINE) ให้ fallback ไปอ่านจากชื่อไฟล์ (เช่น `IMG_20261208_095326.jpg`, `VID_20261208_091900.mp4`) หรือเวลาแก้ไขไฟล์
2. **จัดน้ำหนักเน้นวิดีโอก่อน + คัดเหตุการณ์สำคัญ**
   - ตั้งสัดส่วนคร่าวๆ เช่น **วิดีโอ 80–85%** ของงบเวลา (≤ 300 วินาที), แทรกภาพนิ่ง `.jpg` เฉพาะช่วงเวลาที่ไม่มีวิดีโอหรือช็อตไฮไลต์สำคัญ (ภาพละ 2–3 วินาที)
   - สำหรับ `.mp4` ที่ยาว ให้สกัดภาพตัวอย่างทุก 3–5 วินาที (หรือใช้ `PySceneDetect`) + ถอดเสียงด้วย Whisper เพื่อให้ AI เลือกช่วง `in_sec`–`out_sec` ที่เป็นไฮไลต์จริง
3. **โครงสร้างตัวอย่าง `edit_plan.json`**

```json
{
  "title": "สรุปเหตุการณ์ 8 ธ.ค. 2026",
  "max_duration_sec": 300,
  "items": [
    {
      "order": 1,
      "type": "video",
      "path": "D:/events/2026-12-08/VID_20261208_091900.mp4",
      "captured_at": "2026-12-08T09:19:00+07:00",
      "in_sec": 4.5,
      "out_sec": 18.0,
      "reason": "เปิดงานและบรรยากาศช่วงเช้า",
      "caption": "09:19 น. เริ่มกิจกรรม"
    },
    {
      "order": 2,
      "type": "image",
      "path": "D:/events/2026-12-08/IMG_20261208_095326.jpg",
      "captured_at": "2026-12-08T09:53:26+07:00",
      "duration_sec": 2.5,
      "reason": "ภาพหมู่ช่วงที่ไม่มีวิดีโอ",
      "caption": "09:53 น. ถ่ายภาพร่วมกัน"
    }
  ]
}
```

### Stage 2: ประกอบ Timeline ผ่าน Concat MCP (หรือทางเลือกอื่น)

- ส่ง `edit_plan.json` ให้ Agent เรียกตามลำดับ:
  `project_create` → `media_import` → `clips_add_sequence` / `clip_trim` → `title_add` → `preview_frame` (ตรวจภาพ) → `project_save` → `export_start`
- **ข้อควรระวังบน Windows สำหรับ Concat MCP:** หากไฟล์ฟุตเทจอยู่นอก Home folder (เช่น `D:\events`) ต้องกำหนดตัวแปร environment `CONCAT_MCP_ROOTS=D:\events` ให้ MCP server เข้าถึงได้ในโหมด `headless`

---

## เชื่อมโยงกับเนื้อหาอื่นในคลัง

- [automated-photo-video.md](automated-photo-video.md) — Pipeline สร้างวิดีโอเล่าเรื่องยาว ~10 นาทีจากภาพถ่าย (`storyboard.json` + `edge-tts` + FFmpeg / Remotion / Concat MCP)
- [07-photo-story-ideas.md](../07-photo-story-ideas.md) — หลักการเล่าเรื่องจากภาพถ่ายจริง และข้อควรระวังเรื่อง EXIF
- [kruapiwat/02-gemini-ffmpeg-tts.md](../kruapiwat/02-gemini-ffmpeg-tts.md) — การใช้ FFmpeg + Edge-TTS และเปรียบเทียบเสียงพากย์ไทย
