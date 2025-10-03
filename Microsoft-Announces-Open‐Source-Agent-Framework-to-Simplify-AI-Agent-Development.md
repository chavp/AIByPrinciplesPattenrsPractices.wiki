## สรุป [Microsoft Agent Framework](https://www.infoq.com/news/2025/10/microsoft-agent-framework/)

Microsoft ได้ประกาศเปิดตัว Microsoft Agent Framework ซึ่งเป็น open-source SDK ที่ออกแบบมาเพื่อทำให้การสร้างและติดตั้ง AI agents ง่ายขึ้นสำหรับนักพัฒนาทุกระดับ

**จุดเด่นสำคัญ:**

**การรวมเทคโนโลยี**
Framework นี้รวมความสามารถจาก 2 โปรเจกต์ที่แยกกันมาก่อนคือ Semantic Kernel (สำหรับองค์กร) และ AutoGen (สำหรับการทดลองแบบ multi-agent)

**ความง่ายในการใช้งาน**
นักพัฒนาสามารถสร้าง AI agents ได้ด้วยโค้ดไม่ถึง 20 บรรทัด โดยไม่ต้องมีความเชี่ยวชาญด้าน AI โดยเฉพาะ

**4 เสาหลักของ Framework:**

1. **Open Standards & Interoperability** - รองรับ Model Context Protocol (MCP), การสื่อสาร Agent-to-Agent (A2A), และ OpenAPI
2. **Pipeline for Research** - นำเอา orchestration patterns จาก AutoGen มาใช้ในระดับองค์กร
3. **Extensible by Design** - เชื่อมต่อกับ Azure AI Foundry, Microsoft Graph, SharePoint และบริการอื่นๆ พร้อม configuration แบบ YAML/JSON
4. **Ready for Production** - มี observability ผ่าน OpenTelemetry, Azure Monitor, การยืนยันตัวตนผ่าน Entra ID และรองรับ CI/CD

**การติดตั้ง:**
รองรับทั้ง Python (ผ่าน pip) และ .NET (ผ่าน NuGet)

Microsoft เน้นว่า Framework นี้เป็นวิวัฒนาการตามธรรมชาติที่รวมนวัตกรรมและความเสถียรเข้าด้วยกัน ปัจจุบันมีให้ใช้งานในรูปแบบ preview แล้วผ่าน GitHub และ package managers