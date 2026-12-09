# AIVideoKM — คลังความรู้: ทำคลิปวิดีโอ/การ์ตูนด้วย AI

คลังสรุปวิธีทำคลิปวิดีโอ/การ์ตูนด้วย AI จากช่อง YouTube ภาษาไทย และแนวทาง Pipeline การใช้งานจริง ปัจจุบันมี 3 ชุด:

- **ชุดที่ 1** — ครู... เล่าเรื่อง (@Teerawattappala): การ์ตูนกระดาษตัดแปะ 30 วินาที 6 บท
- **ชุดที่ 2** — ครูอภิวัฒน์ "สอนสร้างสื่อ" (@KruApiwat): ซีรีส์ Claude สร้างคลิป + สาย Gemini/ffmpeg + สายเจนวิดีโอตรง
- **ชุดที่ 3** — Automated Video Pipeline: สร้างวิดีโอเล่าเรื่องจากภาพถ่าย, วิดีโอสรุปเหตุการณ์, และแปลซับ/พากย์เสียงอัตโนมัติด้วย Claude Code / Antigravity (`storyboard.json` / `edit_plan.json` + `edge-tts` + FFmpeg / Remotion / Video Editor MCP / VideoLingo)

---

## ชุดที่ 1 — ครู... เล่าเรื่อง: สอนทำการ์ตูนกระดาษตัดแปะด้วย AI

สรุปจากชุดวิดีโอ **"สอนทำการ์ตูนกระดาษตัดแปะด้วย AI"** ของช่อง
[ครู... เล่าเรื่อง (@Teerawattappala)](https://www.youtube.com/@Teerawattappala) — 6 บท รวม ~15 นาที
สอนทำการ์ตูนสั้น 30 วินาที (ตัวละคร 2 ตัว + เสียงพากย์ + เพลง + SFX) บนคอมเครื่องเดียว
โดยไม่ต้องวาดรูป ตัดต่อ หรือเขียนโค้ด

### สารบัญ

| บท | ไฟล์ | เนื้อหา | วิดีโอ |
|---|---|---|---|
| 1 | [01-overview.md](01-overview.md) | ภาพรวม 5 ขั้นตอน + สิ่งที่ต้องเตรียม + ค่าใช้จ่าย | [FvsuhUnk0ow](https://youtu.be/FvsuhUnk0ow) |
| 2 | [02-setup.md](02-setup.md) | เตรียมคอม: Git, Claude app, โฟลเดอร์งาน, ให้ AI ติดตั้งที่เหลือ | [37D6cMqAlIc](https://youtu.be/37D6cMqAlIc) |
| 3 | [03-script.md](03-script.md) | เขียนเรื่องและบทพูด — สูตรตลก 3 จังหวะ, 8 ประโยค | [QimZ1hr_7dI](https://youtu.be/QimZ1hr_7dI) |
| 4 | [04-images.md](04-images.md) | สร้างภาพ 12 ภาพ — ตัวละครหน้าเดิมทุกภาพ, พื้นโปร่งใส | [pbIUS0fi42U](https://youtu.be/pbIUS0fi42U) |
| 5 | [05-voice.md](05-voice.md) | ทำเสียงพากย์ด้วย AI ของ Google (8 ประโยค) | [SrlwJXz-rBg](https://youtu.be/SrlwJXz-rBg) |
| 6 | [06-assemble.md](06-assemble.md) | ให้ AI ประกอบฉาก + ส่งออกเป็นไฟล์วิดีโอ | [pKn2IgcSbMU](https://youtu.be/pKn2IgcSbMU) |
| 7 | [07-photo-story-ideas.md](07-photo-story-ideas.md) | ไอเดีย: วิดีโอเล่าเรื่องยาวจากภาพถ่ายจริง + แบ่งงาน Claude/Antigravity + upscale | — |

### วิธีใช้คลังนี้

1. อ่าน `01-overview.md` ก่อนเพื่อเข้าใจภาพรวมและค่าใช้จ่าย
2. ทำตามลำดับบท 2 → 6 (แต่ละบทต่อยอดจากบทก่อนหน้า)
3. ไฟล์คำสั่ง (prompt) จริงของครูอยู่ใน Google Docs ที่ลิงก์ใต้แต่ละวิดีโอ — **ต้องใช้ร่วมกับเอกสารนี้**
   เพราะ auto-caption อ่านข้อความบนจอไม่ได้

### คุณภาพของข้อมูล (อ่านก่อนอ้างอิง)

- เอกสารทั้งหมดสรุปจาก **auto-caption ภาษาไทย (ASR)** + **description** ของวิดีโอ
- ASR แปลงชื่อเฉพาะเพี้ยนบ่อย (`Git` → "กิจ", `Claude` → "clot/CL", `claude.ai` → ".com")
  เอกสารนี้แก้กลับเป็นชื่อจริงตามบริบท และระบุไว้ในหัวข้อ "หมายเหตุความแม่นยำ" ของแต่ละบท
- **บท 5 และ 6** YouTube ไม่ให้ caption ภาษาไทย (HTTP 429 / ไม่มี track) → ดาวน์โหลดเฉพาะเสียง
  แล้วถอดเองด้วย `faster-whisper` medium บนเครื่อง (CPU, ไม่ใช้ API ภายนอก) ได้เนื้อหาจริงครบทุกขั้น
  แต่ ASR ยังเพี้ยนชื่อเฉพาะบางคำ — แต่ละบทระบุที่มาและคำที่แก้ไว้ในหัวข้อหมายเหตุแล้ว
- ตัวเลข/ราคา (เช่น Claude Pro $20/เดือน) เป็นคำกล่าวของครูในคลิป ไม่ใช่การตรวจสอบราคาปัจจุบัน

---

## ชุดที่ 2 — ครูอภิวัฒน์ "สอนสร้างสื่อ": สร้างวิดีโอด้วย AI

สรุปจากช่อง [ครูอภิวัฒน์ "สอนสร้างสื่อ" (@KruApiwat)](https://www.youtube.com/@KruApiwat)
(อภิวัฒน์ วงศ์กัณหา, ผู้ติดตามมากกว่า 300,000 คน) — เน้นวิดีโอสอนสร้างคลิปด้วย AI
ช่วงปลาย พ.ย.–ต้น ธ.ค. 2026 สรุปเมื่อ 2026-12-06 ดูภาพรวมที่ [kruapiwat/README.md](kruapiwat/README.md)

| ไฟล์ | เนื้อหา |
|---|---|
| [kruapiwat/01-claude-series.md](kruapiwat/01-claude-series.md) | ชุดซีรีส์ EP3–EP12: ใช้ Claude (ฟรี) สร้างคลิป — ติดตั้ง, MCP, เสียงพากย์, ภาพนิ่งเป็นวิดีโอ, คลิป 2D/3D, พร้อมพ์ตัวอย่าง EP12 |
| [kruapiwat/02-gemini-ffmpeg-tts.md](kruapiwat/02-gemini-ffmpeg-tts.md) | สาย Gemini: EP1 สร้างวิดีโอฟรีด้วย ffmpeg + Edge-TTS, Gemini Pro ทำสื่อครบวงจร, เปรียบเทียบเสียงพากย์ 3 ทาง |
| [kruapiwat/03-generative-video.md](kruapiwat/03-generative-video.md) | สายเจนวิดีโอตรง: fal.ai Motion Control ให้ภาพเต้น, 3 ขั้นตอน ChatGPT → Sora → Canva, คลิปฟรีสำหรับมือใหม่ |

**ประเด็นเด่นของชุดนี้**
- **Claude ไม่ได้เจนวิดีโอ มันเขียนโค้ด** — เขียนแอนิเมชันเป็น HTML/CSS/JS แล้วเรนเดอร์ทีละเฟรมด้วย headless Chrome + FFmpeg ตัวละครหน้าเดิม ข้อความไทยไม่เพี้ยน แก้ได้ทีละจุด
- **MCP ลดขั้นตอน** — ต่อ Filesystem / สร้างภาพ / ElevenLabs แล้ว Claude ทำงานต่อจากไฟล์ในเครื่องได้เลย
- **เสียงพากย์ไทย 3 ทาง** — ElevenLabs, Google AI Studio (Gemini TTS, ฟรี), Edge-TTS (ฟรี)
- **เริ่มง่ายสุด**: ChatGPT สร้างภาพ → Sora ภาพเป็นวิดีโอ → Canva ร้อยเรียง (3 ขั้นตอน)
- สรุปจากหน้าช่อง + description ของวิดีโอ (ไม่ได้ถอดเสียงเต็มทุกคลิป) รายละเอียดข้อจำกัดอยู่ใน [kruapiwat/README.md](kruapiwat/README.md)

---

## ชุดที่ 3 — Automated Video Pipeline: สร้างวิดีโอเล่าเรื่อง & สรุปเหตุการณ์อัตโนมัติ

แนวทางใช้ **Claude Code** หรือ **Antigravity** สั่งรันอัตโนมัติทั้ง Pipeline ทั้งสายภาพถ่ายเล่าเรื่องยาว ~10 นาที และสายสรุปเหตุการณ์ ≤ 5 นาทีจาก `.jpg` + `.mp4` ปนกัน พร้อมเปรียบเทียบ Video Editor MCP (สรุปจาก [Gemini Share 1](https://share.gemini.google/4KI7L8M5H8uk) เมื่อ 2026-12-06 และ [Gemini Share 2](https://share.gemini.google/dlnvEZos8MXM) เมื่อ 2026-12-09)

| ไฟล์ | เนื้อหา |
|---|---|
| [pipelines/automated-photo-video.md](pipelines/automated-photo-video.md) | โครงสร้าง `storyboard.json`, พากย์เสียงไทยอัตโนมัติด้วย `edge-tts`, เปรียบเทียบ **Python + FFmpeg** vs **Remotion (React)** vs **Concat (MCP)**, มิกซ์ BGM ด้วย Audio Ducking และเคล็ดลับ Scene Cache / Draft mode สำหรับคลิปยาว |
| [pipelines/event-recap-mcp.md](pipelines/event-recap-mcp.md) | Pipeline สรุปเหตุการณ์ ≤ 5 นาทีจาก `.jpg`/`.heic` + `.mp4` เรียงตาม metadata + เปรียบเทียบ **`jub0t/Concat`** vs **`storytold/filmcraft`** vs **[`kajisho5/ffmpeg-skill`](https://github.com/kajisho5/ffmpeg-skill)** + บทเรียนจากงานจริง (กันสั่น 2-pass `vidstab`, แก้ `zoompan` กระตุก, แพนพาโนรามา, Contact Sheets ประหยัด token, `loudnorm` -14 LUFS และ `look.py` ตรวจภาพผลลัพธ์) |
| [pipelines/videolingo.md](pipelines/videolingo.md) | **[`Huanshere/VideoLingo`](https://github.com/Huanshere/VideoLingo)** — Pipeline แปลซับ 2 ภาษา, ตัดคำระดับคำ (`Qwen3-ASR` + `ForcedAligner`), คุมคำศัพท์เฉพาะ (`terminology.json`), พากย์/โคลนเสียง (`GPT-SoVITS` / `CosyVoice2` / `Edge-TTS`) และสั่งงานผ่าน Local HTTP API (`uv run start.py --api`) |

**ประเด็นเด่นของชุดนี้**
- **ไฟล์กลาง `storyboard.json` / `edit_plan.json`** — แยกขั้นตอน Pre-processing (สแกนไฟล์, normalize metadata เวลา, คัดช็อต/จับคู่บทพากย์) ด้วย Python ออกจากขั้นตอนประกอบวิดีโอ เพื่อไม่ให้ AI สแกนไฟล์ดิบผ่าน MCP ตรงๆ จนเปลือง context
- **พากย์เสียงฟรีแบบ Batch ด้วย `edge-tts`** — เสียงไทย `th-TH-PremwadeeNeural` (หญิง) / `th-TH-NiwatNeural` (ชาย) ได้ทั้ง `.mp3` และซับ `.srt`/`.vtt`
- **เลือกสาย Render / MCP ตามงาน** — **Python + FFmpeg** (หรือ `kinocut`) เร็วและเสถียรสุดแบบ Zero GUI, **`jub0t/Concat`** เด่นสุดสำหรับ Hybrid AI + GUI บน Windows (MCP กระชับ, มี `preview_frame` และ Whisper offline), **`storytold/filmcraft`** เด่นสาย Premiere Pro + Live Mode, **Remotion** สำหรับงานโมชัน/Template, หรือเจน **`.fcpxml`/`.kdenlive`** เข้า DaVinci Resolve (Free) / Kdenlive โดยตรง
- **แปลซับ 2 ภาษา & พากย์เสียงทับอัตโนมัติ** — **[`Huanshere/VideoLingo`](https://github.com/Huanshere/VideoLingo)** ครบจบทั้งถอดเสียง (`Qwen3-ASR`), คุมคำศัพท์, แปลซับ 2 ภาษา, พากย์/โคลนเสียง (`GPT-SoVITS` / `CosyVoice2` / `Edge-TTS`) และมี Local HTTP API (`localhost:8000`) ให้ AI Agent สั่งรันเป็นขั้นตอนได้ (ถ้าต้นฉบับเป็นภาษาไทย แนะนำส่ง `.srt` จาก `faster-whisper` เข้าไปแปล)

---

## หมายเหตุลิขสิทธิ์

เนื้อหาต้นทางเป็นของช่อง **ครู... เล่าเรื่อง**, **ครูอภิวัฒน์ "สอนสร้างสื่อ"** และบันทึกแนวทาง Pipeline จากการวิเคราะห์ด้วย Gemini
เอกสารในคลังนี้เป็นการสรุปเพื่อการเรียนรู้
ไม่ใช่การคัดลอกสคริปต์หรือไฟล์คำสั่งของเจ้าของ (ไฟล์คำสั่งอยู่ใน Google Docs ของเจ้าของและต้อง login)
