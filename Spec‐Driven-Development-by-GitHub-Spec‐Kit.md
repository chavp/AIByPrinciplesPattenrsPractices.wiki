## สรุป GitHub Spec Kit: Spec-Driven Development

Spec-Kit เป็นเครื่องมือที่พัฒนาโดย GitHub เพื่อส่งเสริมแนวคิด "Spec-Driven Development" ซึ่งเป็นการพลิกแนวคิดการพัฒนาซอฟต์แวร์แบบดั้งเดิม

Spec-Kit เป็น toolkit แบบ open source ที่พัฒนาโดย GitHub เพื่อปรับปรุงวิธีการใช้ AI coding agents ให้มีประสิทธิภาพมากขึ้น โดยเน้นการสร้าง specification ที่ชัดเจนแทนการ "vibe coding" แบบคร่าวๆ

### ปัญหาที่แก้ไข
ปัญหาของการใช้ AI coding agents แบบเดิมคือการได้โค้ดที่ดูถูกต้องแต่ไม่ทำงานตามที่ต้องการ หรือแก้ปัญหาได้เพียงบางส่วน เนื่องจากการให้คำสั่งที่คลุมเครือ

### กระบวนการ 4 ขั้นตอน

1. **Specify (ระบุ)**: สร้างคำอธิบายระดับสูงของสิ่งที่จะสร้างและเหตุผล โดย AI จะสร้าง specification รายละเอียด เน้นที่ user journey และ experience

2. **Plan (วางแผน)**: ให้ข้อมูลทางเทคนิค เช่น technology stack, architecture, ข้อจำกัด และ AI จะสร้างแผนการใช้งานที่ครอบคลุม

3. **Tasks (งาน)**: AI แบ่งแยก spec และ plan ออกเป็นงานเล็กๆ ที่สามารถทำและทดสอบแยกกันได้

4. **Implement (พัฒนา)**: AI ทำงานทีละชิ้น โดยนักพัฒนาตรวจสอบการเปลี่ยนแปลงที่เน้นจุดแทนการดูโค้ดหลายพันบรรทัด

### เหตุผลที่ได้ผล
วิธีนี้ทำงานได้ดีเพราะ language models เก่งในการทำ pattern completion แต่ไม่เก่งในการอ่านใจ การให้ specification ที่ชัดเจนช่วยให้ AI รู้ว่าจะสร้างอะไร สร้างอย่างไร และตามลำดับใด

### 3 กรณีใช้งานที่เหมาะ

1. **Greenfield projects**: โครงการใหม่ตั้งแต่เริ่มต้น
2. **Feature work**: การเพิ่มฟีเจอร์ในระบบที่มีอยู่ ช่วยให้โค้ดใหม่เข้ากับระบบเดิมได้ดี
3. **Legacy modernization**: การสร้างระบบใหม่จากระบบเก่า โดยแยกเอา business logic ที่สำคัญมาสร้างใหม่

### เป้าหมายอนาคต
การเปลี่ยนจาก "โค้ดคือแหล่งความจริง" เป็น "ความต้องการคือแหล่งความจริง" โดย specification จะกลายเป็นแหล่งความจริงและกำหนดสิ่งที่จะสร้าง

Spec Kit ทำงานร่วมกับ AI coding assistants ต่างๆ เช่น GitHub Copilot, Claude Code และ Gemini CLI โดยใช้ commands เช่น `/specify`, `/plan`, `/tasks` เพื่อควบคุมกระบวนการพัฒนา

**แนวคิดหลัก:**
- แทนที่จะเขียนโค้ดก่อนแล้วค่อยเขียน spec Spec-Driven Development จะให้เขียน specification ก่อนและใช้ AI ในการแปลง spec เหล่านั้นให้เป็นโค้ดที่ทำงานได้จริง
- เน้นการบอก "อะไร" และ "ทำไม" มากกว่า "อย่างไร"
- ใช้ความสามารถของ AI models ขั้นสูงในการแปลความหมายจาก specification

**วิธีการใช้งาน:**
1. **ติดตั้งและเริ่มต้นโปรเจค:** `uvx --from git+https://github.com/github/spec-kit.git specify init <PROJECT_NAME>`
2. **ใช้คำสั่ง `/specify`** เพื่ออธิบายสิ่งที่ต้องการสร้าง โดยเน้นที่ความต้องการและเหตุผล
3. **ใช้คำสั่ง `/plan`** เพื่อกำหนด tech stack และสถาปัตยกรรม
4. **ใช้คำสั่ง `/tasks`** เพื่อสร้างรายการงานที่ต้องทำ

**AI Agents ที่รองรับ:**
- Claude Code
- GitHub Copilot
- Gemini CLI
- Cursor

**ข้อกำหนดระบบ:**
- Linux/macOS (หรือ WSL2 บน Windows)
- Python 3.11+
- Git
- uv สำหรับ package management
- AI coding agent ตัวใดตัวหนึ่งที่รองรับ

**จุดมุ่งหมายของการทดลอง:**
- สร้างแอปพลิเคชันด้วย tech stack ที่หลากหลาย
- พิสูจน์ว่า Spec-Driven Development ไม่ขึ้นอยู่กับเทคโนโลยีใดเทคโนโลジีหนึ่ง
- รองรับการพัฒนาแอปพลิเคชันที่สำคัญระดับองค์กร
- รองรับ design systems และข้อกำหนดการปฏิบัติตามกฎระเบียบ

โปรเจคนี้เป็นโอเพนซอร์สภายใต้ MIT License และเป็นการทดลองแนวทางใหม่ในการพัฒนาซอฟต์แวร์ที่อาศัย AI เป็นหลัก

***

> powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

> $env:Path = "C:\Users\Parinya.c\.local\bin;$env:Path"

> uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

ติดตั้ง gemini

> npm install -g @google/gemini-cli@nightly

ทางเลือกอื่น copilot, claud code

> npm install -g @github/copilot

> npm install -g @anthropic-ai/claude-code

สร้าง project ให้เลือก gemini

> specify init <PROJECT_NAME>

> specify check

> cd <PROJECT_NAME>

> gemini

^^