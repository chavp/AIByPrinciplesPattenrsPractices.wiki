Spec-Kit เป็นเครื่องมือที่พัฒนาโดย GitHub เพื่อส่งเสริมแนวคิด "Spec-Driven Development" ซึ่งเป็นการพลิกแนวคิดการพัฒนาซอฟต์แวร์แบบดั้งเดิม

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
> specify init <PROJECT_NAME>
> specify check
> npm install -g @google/gemini-cli@nightly