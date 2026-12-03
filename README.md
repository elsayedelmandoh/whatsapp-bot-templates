# WhatsApp Bot Templates 🤖💬

تمبلتس بوتات واتساب بالعربي للبيزنس الصغير: بترد على العملاء فوراً، بتحجز المواعيد، وبتفكّرهم قبل ميعادهم. فيه ٣ تمبلتس جاهزة: العيادات 🦷، الكروس فيت 🏋️، والمدرسين 📚.

الفكرة باختصار: أي بيزنس بيستقبل استفسارات على واتساب طول اليوم (الأسعار، المواعيد، العنوان) يقدر يحط بوت يرد في ثواني ويحجز ويبعت تذكير. وكله مبني بأدوات مجانية 100%.

📄 **تمبلت العيادات** 🦷 (سيناريو المحادثة + الـ tech stack + خطوات التنفيذ خطوة بخطوة، والبوت بيحجز في جدول العيادة وبيبعت reminder للمريض قبل ميعاده بـ ٢٤ ساعة عشان يقلل الـ no-shows):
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
