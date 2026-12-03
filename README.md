# Clinic WhatsApp Bot Demo 🦷🤖

بوت واتساب للعيادات بالعربي: بيرد على المرضى فوراً، بيحجز المواعيد، وبيفتكرهم قبل ميعادهم.

الفكرة باختصار: أي عيادة بتستقبل استفسارات على واتساب طول اليوم (الأسعار، المواعيد، العنوان). البوت بيرد في ثواني، بيحجز في جدول العيادة، وبيبعت reminder للمريض قبل ميعاده بـ ٢٤ ساعة عشان يقلل الـ no-shows. وكله مبني بأدوات مجانية 100%.

📄 **المواصفات الكاملة** (سيناريو المحادثة + الـ tech stack + خطوات التنفيذ خطوة بخطوة):
[docs/clinic-whatsapp-bot-demo.md](docs/clinic-whatsapp-bot-demo.md)

📄 **تمبلت الكروس فيت** 🏋️ (حجز الكلاسات + waitlist + check-in أسبوعي + تذكير تجديد الاشتراك):
[docs/crossfit-whatsapp-bot-demo.md](docs/crossfit-whatsapp-bot-demo.md)

📄 **تمبلت المدرسين** 📚 (شات باسم المدرس متدرب على مذكرته بس: شرح في حدود المنهج + حل مسايل بالصورة + تقرير أسبوعي للمدرس):
[docs/tutor-whatsapp-bot-demo.md](docs/tutor-whatsapp-bot-demo.md)

## Stack
- WhatsApp Cloud API (Meta) — مجاني
- n8n — workflow engine مجاني (self-hosted)
- Google Sheets — جدول المواعيد
- Groq / Gemini free tier — الردود الذكية بالعربي
