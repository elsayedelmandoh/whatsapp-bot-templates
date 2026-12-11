# WhatsApp Bot Templates 🤖💬

تمبلتس بوتات واتساب بالعربي للبيزنس الصغير: بترد على العملاء فوراً، بتحجز المواعيد، وبتفكّرهم قبل ميعادهم. فيه ٤ تمبلتس: العيادات 🦷، الكروس فيت 🏋️، المدرسين 📚، والكشف المنزلي 🏠 (pilot).

الفكرة باختصار: أي بيزنس بيستقبل استفسارات على واتساب طول اليوم (الأسعار، المواعيد، العنوان) يقدر يحط بوت يرد في ثواني ويحجز ويبعت تذكير. وكله مبني بأدوات مجانية 100%.

## 🧠 الدرس الأساسي: المحرك عام، الوجه متخصص

- **المحرك واحد:** engine واحد للحجز والمحادثة (booking + conversation) بيشغّل كل التمبلتس.
- **الوجه متخصص:** كل niche عندها نفس الوجع (طلبات كتير + فلوس بتضيع من الردود اللي اتأخرت أو اتنسيت) بتاخد skin/template مخصوص ليها.
- **ممنوع** نبني منتج scheduling عام (horizontal) لأنه بينافس Calendly والكل. القيمة في الـ skin المتخصص: سيناريوهاته، مصطلحات المجال، وقصة البيع بتاعته.
- كل niche جديدة = skin جديد يتضاف في الريبو ده.

📄 **تمبلت العيادات** 🦷 (سيناريو المحادثة + الـ tech stack + خطوات التنفيذ خطوة بخطوة، والبوت بيحجز في جدول العيادة وبيبعت reminder للمريض قبل ميعاده بـ ٢٤ ساعة عشان يقلل الـ no-shows):
[docs/clinic-whatsapp-bot-demo.md](docs/clinic-whatsapp-bot-demo.md)

📄 **تمبلت الكروس فيت** 🏋️ (حجز الكلاسات + waitlist + check-in أسبوعي + تذكير تجديد الاشتراك):
[docs/crossfit-whatsapp-bot-demo.md](docs/crossfit-whatsapp-bot-demo.md)

📄 **تمبلت المدرسين** 📚 (شات باسم المدرس متدرب على مذكرته بس: شرح في حدود المنهج + حل مسايل بالصورة + تقرير أسبوعي للمدرس):
[docs/tutor-whatsapp-bot-demo.md](docs/tutor-whatsapp-bot-demo.md)

📄 **تمبلت الكشف المنزلي** 🏠 (للممرضين والدكاترة والعلاج الطبيعي وسحب التحاليل وجليسات المسنين: triage للطوارئ + حجز في الوقت المتاح بس + نطاق المنطقة + بروفايل ثقة. ده التمبلت رقم ٤ وpilot رخيص، والأولوية للكروس فيت والعيادات والمدرسين):
[docs/home-visit-whatsapp-bot-demo.md](docs/home-visit-whatsapp-bot-demo.md)

> كل المحادثات والأرقام في المستندات دي أمثلة وهمية، مش بتاعة ناس حقيقيين.

## Stack
- WhatsApp Cloud API (Meta) — مجاني
- n8n — workflow engine مجاني (self-hosted)
- Google Sheets — جدول المواعيد
- Groq / Gemini free tier — الردود الذكية بالعربي

## Author

Developed by

* Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
