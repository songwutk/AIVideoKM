# VideoLingo — ทำซับ 2 ภาษา, แปล, ตัดคำ และพากย์เสียงอัตโนมัติ (Subtitle & Dubbing Pipeline)

สรุปจาก repository [Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo) (Python, Apache-2.0, ~19.5k stars, เอกสารทางการ: [docs.videolingo.io](https://docs.videolingo.io)) — เครื่องมือสาย **"แปลคลิป + ทำซับ 2 ภาษา + พากย์เสียงทับ"** แบบครบวงจรในหน้าเว็บ Streamlit และมี **Local HTTP API** สำหรับให้ AI Agent (Claude Code / Antigravity) สั่งงานอัตโนมัติได้

> **จุดต่างจาก `automated-photo-video.md` และ `event-recap-mcp.md`**:
> สองไฟล์ก่อนหน้าเน้น **ประกอบภาพ/คลิปดิบขึ้นมาเป็นวิดีโอใหม่** ส่วน **VideoLingo** เก่งเรื่อง **เอาวิดีโอที่มีเสียงพูดอยู่แล้วมาถอดเสียง → ตัดบรรทัดซับระดับคำ → คุมคำศัพท์เฉพาะ → แปลเป็นซับ 2 ภาษา → และพากย์เสียงทับ** (รวมถึงโคลนเสียงด้วย GPT-SoVITS / CosyVoice2)

---

## ภาพรวม Pipeline ของ VideoLingo

```text
วิดีโอ / เสียง / ลิงก์ YouTube (yt-dlp) / ไฟล์ .srt ที่มีอยู่แล้ว
   │
   ▼  (1) Speech Recognition & Word-Level Alignment
Qwen3-ASR + Qwen3-ForcedAligner (ค่าเริ่มต้นในเครื่อง) / ElevenLabs / MAI-Transcribe-2 / WhisperX
   │
   ▼  (2) NLP Segmentation + Terminology Extraction
แบ่งประโยคซับตามความหมายและจำกัดความยาว + สกัดคำศัพท์เฉพาะ (terminology.json)
   │  [เลือกหยุดตรวจแก้คำศัพท์ได้: pause_before_translate]
   ▼  (3) LLM Translation (Direct + Optional Reflection & Natural Rewriting)
แปลภาษาผ่าน OpenAI-compatible LLM (เช่น GPT / Claude)
   │  [เลือกหยุดตรวจแก้คำแปลใน Excel ได้: pause_after_translate]
   ▼  (4) Subtitle Render / AI Dubbing (เลือกได้)
ฝังซับเดี่ยว / ซับ 2 ภาษา (Dual Subtitles) หรือพากย์เสียงใหม่ด้วย TTS
```

---

## ความสามารถเด่น

| หมวด | รายละเอียด |
|---|---|
| **นำเข้าได้หลายทาง** | ไฟล์วิดีโอ/เสียงในเครื่อง, ดาวน์โหลดจาก YouTube ผ่าน `yt-dlp`, หรือส่งไฟล์ `.srt` เข้าไปแปลตรงๆ โดยไม่ต้องถอดเสียงใหม่ |
| **ถอดเสียงและจับเวลาแม่นระดับคำ** | ใช้ **Qwen3-ASR + Qwen3-ForcedAligner** รันในเครื่องเป็นค่าเริ่มต้น (บน Apple Silicon ใช้ MLX) หรือเลือก **ElevenLabs** / **MAI-Transcribe-2** (ผ่าน Azure Speech หรือ OpenRouter) / **WhisperX** (ติดตั้งเพิ่มเอง) |
| **ตัดซับระดับ Netflix + คุมคำศัพท์** | ใช้ NLP + AI ตัดแบ่งบรรทัดไม่ให้คำขาดกลางคัน, สกัดคำศัพท์เฉพาะ (`terminology.json`) ให้แปลชื่อคน/ศัพท์เทคนิคตรงกันทั้งคลิป และมีโหมดทบทวนสำนวน (Reflection) |
| **พากย์เสียง & โคลนเสียง (Dubbing)** | รองรับ **GPT-SoVITS** (โคลนเสียงตัวเอง), **CosyVoice2** (SiliconFlow), **Fish Audio**, **F5-TTS**, **OpenAI TTS**, **Edge-TTS** และต่อ backend เองได้ใน `core/tts_backend/custom_tts.py` |
| **จุดหยุดให้คนตรวจ (Human-in-the-loop)** | ตั้ง `pause_before_translate: true` เพื่อแก้ `output/log/terminology.json` หรือ `pause_after_translate: true` เพื่อแก้คอลัมน์ Translation ใน `output/log/translation_results.xlsx` แล้วสั่งทำต่อได้ |
| **Resume & Cache** | เก็บผลลัพธ์แต่ละขั้นไว้ใน `output/` หากสะดุดกลางทางสามารถรันซ้ำต่อจากจุดเดิมได้โดยไม่เสียเครดิตย้อนหลัง |

---

## การติดตั้งและเริ่มต้นใช้งาน

รองรับ **Windows**, **macOS** (Apple Silicon / Intel) และ **Linux**

- **Windows (แบบคลิกเดียว)**: โหลด Source code (zip) จากหน้า [Releases](https://github.com/Huanshere/VideoLingo/releases/latest) แตกไฟล์แล้วดับเบิลคลิก `OneKeyStart.bat` (จะติดตั้ง `uv`, Python 3.12, dependencies และ FFmpeg ให้อัตโนมัติ) จากนั้นใส่ API URL / Key / Model ในแถบด้านข้างของหน้าเว็บ Streamlit
- **ติดตั้งจาก Source (Windows / macOS / Linux)**:
  ```bash
  git clone https://github.com/Huanshere/VideoLingo.git && cd VideoLingo
  uv run start.py
  ```
- **Docker (Linux + NVIDIA GPU)**: มี Dockerfile พร้อมรองรับ CUDA 12.8.1 (`docker build -t videolingo .` และรันพอร์ต `8501`)

---

## การสั่งงานอัตโนมัติผ่าน Local HTTP API (สำหรับ AI Agent / Script)

ตั้งแต่เวอร์ชันล่าสุด VideoLingo เปลี่ยนจาก Excel batch mode มาเป็น **Local HTTP API** (ใช้ pipeline เดียวกับ Streamlit และตั้งค่าผ่าน `config.yaml`)

```bash
uv run start.py --api
```
เซิร์ฟเวอร์จะเปิดที่ `http://127.0.0.1:8000` (ดู Swagger Docs ได้ที่ `/docs`) — ทำงานทีละ 1 งาน (ถ้าส่งซ้อนขณะกำลังทำงานจะได้ HTTP `409`)

### ลูปการทำงานมาตรฐานของ Agent
1. **ส่งไฟล์เข้า**: `POST /input` ด้วย `{"source": "/path/to/video.mp4"}` (หรือใส่ `"subtitles": "/path/to/video.srt"` และตั้ง `"existing": "archive"` หรือ `"replace"` หาก `output/` ไม่ว่าง) → รอ `GET /status` จน `active == false` และ `state == "completed"`
2. **สั่งประมวลผล**: `POST /run`
   ```json
   {"stage": "all", "target_language": "zh", "dubbing": true}
   ```
   - `stage`: `transcribe` (หยุดแค่สร้าง `src.srt`), `subtitles`, `dubbing`, หรือ `all`
   - หากเปิด `pause_before_translate` / `pause_after_translate` ไว้ ระบบจะหยุดที่ `state: "paused"` ให้แก้ไฟล์แล้วเรียก `POST /resume` เพื่อทำต่อ
3. **ดึงผลลัพธ์และเก็บเข้าคลัง**: ดาวน์โหลดจาก `GET /files/<filename>` (หรือหยิบจากโฟลเดอร์ `output/`) แล้วเรียก `POST /archive` ก่อนเริ่มคลิปถัดไป

---

## ข้อจำกัดและข้อควรระวัง (จากเอกสารต้นทาง)

1. **ภาษาที่รองรับในการถอดเสียง (Local Qwen3-ASR)**: README ระบุภาษาต้นทางหลักไว้ 8 ภาษา (อังกฤษ, รัสเซีย, ฝรั่งเศส, เยอรมัน, อิตาลี, สเปน, ญี่ปุ่น, จีน) — **ยังไม่มีภาษาไทยในรายการหลักของ Local ASR** หากต้นฉบับเป็นเสียงไทย แนะนำให้ถอดเป็น `.srt` ด้วย `faster-whisper` มาก่อนแล้วส่งเข้า VideoLingo ผ่านพารามิเตอร์ `subtitles` หรือใช้ผู้ให้บริการ Cloud ASR ที่รองรับภาษาไทย
2. **เสียงรบกวนและเสียงพูดหลายภาษา**: เสียงพื้นหลังมีผลต่อความแม่นยำของการจับเวลาคำ (ควรแยกเสียงร้อง/เสียงพูดก่อนหากมีเพลงดัง) และในหนึ่งช่วงเสียงควรมีภาษาหลักภาษาเดียว
3. **ข้อจำกัดการพากย์ (Dubbing)**: ระบบพากย์ยัง **ไม่แยกเสียงตัวละครอัตโนมัติ** (ใช้เสียง TTS เดียวทั้งคลิป) และบน Intel Mac โหมดพากย์จะใช้เสียงพากย์ใหม่โดยไม่ได้มิกซ์เสียงพื้นหลังเดิมเข้าไปด้วย
4. **โครงสร้าง JSON ของ LLM**: ต้องใช้โมเดล LLM ที่ตอบ JSON ตามโครงสร้างได้แม่นยำ (หากพังให้เช็ก `output/gpt_log/error.json`)
