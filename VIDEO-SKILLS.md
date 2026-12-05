# دليل أدوات إنتاج الفيديو

الدليل ده بيجمع الأدوات اللي نقدر نستخدمها في خط إنتاج واحد: من الفكرة والسكريبت، لتوليد المشاهد، ثم الصوت والترجمة والمونتاج والرندر النهائي.

**آخر تحقق للمصادر والروابط: 5 ديسمبر 2026.**

## Muse: الوكيل وتوليد الوسائط

Muse من Meta هو وكيل ذكاء اصطناعي، وMeta أعلنت عن Muse Image وMuse Video مع دعم الصوت الأصلي في الفيديو. لازم نفرّق بين واجهة Muse وخدمات الربط الخارجية: لم أجد في وثائق Meta العامة المتاحة واجهة API رسمية مستقلة لتوليد الفيديو. الربط البرمجي المذكور هنا يتم عبر useapi.net كخدمة طرف ثالث، أو Connector/MCP متاح. خدمة useapi توثق إنشاء مقاطع Muse مدتها 10 ثوانٍ بصوت باستخدام حساب Muse؛ ده وصف لتكامل الطرف الثالث، مش ضمان عام لكل حساب أو واجهة Meta.

## جدول الأدوات

| الأداة | الرابط | الاستخدام | المتطلبات / ملاحظات |
|---|---|---|---|
| Muse Image / Muse Video | https://muse.ai/ | وكيل Muse من Meta؛ Meta أعلنت Muse Video مع صوت أصلي، وتكامل useapi يوثق مقاطع 10 ثوانٍ بصوت | حساب Muse؛ مدة 10 ثوانٍ موثقة لتكامل useapi وليست ضمانًا لكل واجهة أو حساب |
| useapi.net Muse MCP | https://useapi.net/docs/api-muse-v1/mcp | خادم MCP مستضاف يوفّر 37 أداة للتعامل مع Muse | توكن useapi.net وحساب Muse؛ طرف ثالث وليس Meta |
| useapi/muse-api | https://github.com/useapi/muse-api | أمثلة وسكريبتات وتكامل MCP وSkill جاهز | توكن useapi؛ Node.js أو Python حسب المثال؛ بعض السكريبتات تحتاج curl وjq |
| FFmpeg | https://ffmpeg.org/ | قص ودمج وتحويل وترميز وحرق ترجمة وتجهيز فيديو رأسي 9:16 | تثبيت FFmpeg محليًا |
| ffmpeg-mcp | https://github.com/none-stack-developer/ffmpeg-mcp | إتاحة عمليات FFmpeg كأدوات MCP للوكيل | Node.js 18+ وFFmpeg وffprobe على PATH |
| Whisper | https://github.com/openai/whisper | تفريغ الكلام متعدد اللغات وإخراج SRT/VTT؛ يمكن تحديد اللغة العربية | Python وحزم المشروع وFFmpeg |
| Gemini Omni Flash | https://ai.google.dev/gemini-api/docs/video | توليد وتعديل فيديو بالصوت؛ Omni 1.2 Flash يدعم من 3 إلى 15 ثانية حسب إعلان Google | Gemini API ومفتاح وفوترة؛ تحقق من النموذج والتوفر والسعر قبل الاستخدام |
| Remotion | https://github.com/remotion-dev/remotion | إنشاء فيديوهات بالكود باستخدام React وتقنيات الويب | Node.js؛ راجع شروط Remotion License، فقد تلزم رخصة شركة |
| MoviePy | https://github.com/Zulko/moviepy | مونتاج وتركيب فيديو وصوت باستخدام Python | Python 3.9+ وFFmpeg |
| Shotstack | https://shotstack.io/ | رندر سحابي من Timeline/JSON عبر REST API | حساب ومفتاح API؛ الرندر الإنتاجي مدفوع، والـSandbox له قيود |

## خط إنتاج مقترح

1. اكتب الفكرة والسكريبت وحدد الجمهور والمنصة والمدة.
2. استخدم Muse أو Gemini لتوليد المشاهد المناسبة، مع مراجعة كل مقطع.
3. جهّز التعليق الصوتي، ثم استخدم Whisper لتفريغه ومراجعة النص والتوقيت.
4. استخدم FFmpeg أو MoviePy أو Remotion لترتيب المقاطع والصوت والترجمة.
5. لو محتاج رندر سحابي، جهّز Timeline بصيغة Shotstack JSON وأرسله عبر API.
6. راجع الفيديو النهائي بصريًا وسمعيًا، خصوصًا المقاس الرأسي 9:16 ووضوح الترجمة.

## تنبيهات قبل التشغيل

- عدد أدوات MCP أو وجود Skill لا يعني أن كل المزايا مجانية.
- useapi.net وسيط خارجي؛ لا ترسل له توكن Meta أو بيانات حسابك إلا بعد مراجعة شروطه وصلاحياته.
- Whisper يفرّغ الصوت، لكن الترجمة إلى لغة أخرى مهمة منفصلة عن التفريغ.
- Gemini Omni Flash وRemotion وShotstack لها نماذج تسعير وشروط استخدام تتغير؛ راجع المصدر الرسمي قبل أي إنتاج مدفوع.
- احتفظ بنسخة من الملفات الأصلية ولا تستبدلها أثناء التجارب.

## المصادر الأساسية

- Meta Muse: https://muse.ai/
- Meta announcement: https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/
- useapi MCP: https://useapi.net/docs/api-muse-v1/mcp
- FFmpeg: https://ffmpeg.org/documentation.html
- ffmpeg-mcp: https://github.com/none-stack-developer/ffmpeg-mcp
- Whisper: https://github.com/openai/whisper
- Gemini API video: https://ai.google.dev/gemini-api/docs/video
- Google Gemini Omni 1.2 Flash announcement: https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/
- Remotion: https://github.com/remotion-dev/remotion
- MoviePy: https://github.com/Zulko/moviepy
- Shotstack API: https://shotstack.io/docs/api/
