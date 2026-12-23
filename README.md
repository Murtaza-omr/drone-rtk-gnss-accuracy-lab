# مختبر دقة RTK وGNSS للمسيّرات | Drone RTK GNSS Accuracy Lab

**المبرمج مرتضى / Programmer Mortada**

- المعاينة | Preview: https://murtaza-omr.github.io/drone-rtk-gnss-accuracy-lab/
- المستودع | Repository: https://github.com/Murtaza-omr/drone-rtk-gnss-accuracy-lab

## بالعربية

أداة حقيقية لتخطيط مسح المسيّرات بـRTK/GNSS مثل أدوات تخطيط GNSS الأمريكية والأوروبية، ونادرة بالعربي في الشرق الأوسط:

- **DOP حقيقي**: أدخل سمت وارتفاع وSNR كل قمر من مستقبِلك، فيُبنى متجه الرؤية في إطار ENU + الساعة ويُعكس `(HᵀH)⁻¹` فعلياً لحساب HDOP/VDOP/PDOP/TDOP/GDOP — لا أرقام جاهزة.
- **ميزانية خطأ RTK**: مواصفة مستقبِلك (مم ثابت + ppm × خط الأساس) + عقوبة هندسة DOP×σ + تقادم تصحيح + خطأ موضع القاعدة (منهجي يُضاف مباشرة)، بأفقية وعمودية منفصلتين.
- **حكم Go / No-Go** بستة فحوص شفافة (أقمار، PDOP، هدفا الدقة، تقادم، فجوة سمت) ودرجة جاهزية 0–100 بتركيب معلن (أقمار 20 + PDOP ‏25 + هدف أفقي 25 + هدف عمودي 15 + تقادم 7 + قطاعات 8).
- مخطط سماء Sky Plot حي ملوّن بالكوكبات مع قناع ارتفاع، رسم ميزانية خطأ، ومنحنى دقة مقابل خط أساس 0–50 كم.
- استيراد CSV للأقمار، تصدير تقرير JSON وCSV وملخص قابل للنسخ، حفظ محلي، ثنائي اللغة عربي RTL / إنجليزي LTR، ومساعد صابونة AI 🔴 يجيب من بياناتك الحية.

**بصراحة:** عامل Float ‏(×5) وقيم DGPS/Standalone الثابتة التخطيطية (400/600 و2500/4000مم، بلا اعتماد على خط الأساس) ومعدل التقادم وσ عوامل تخطيطية معلنة قابلة للتعديل، لا قياس ميداني. تعدد المسارات والأيونوسفير والجيويد غير مشمولة — تحقق على نقطة تحكم معروفة. العيّنة الافتراضية اصطناعية موسومة.

### طريقة الاستخدام
1. انسخ سمت/ارتفاع/SNR كل قمر من شاشة مستقبِل RTK إلى الجدول أو استورد CSV (`الاسم,الكوكبة,السمت,الارتفاع,SNR`).
2. اضبط قناع الارتفاع وخط الأساس ومواصفة مستقبِلك وهدف الدقة.
3. اقرأ لوحة التحكم وحكم Go/No-Go، وجرّب تقريب القاعدة أو تغيير القناع.
4. صدّر التقرير واسأل صابونة AI عن أي مؤشر.

## English

A real RTK/GNSS drone-survey planning tool like US/European GNSS planning apps, rare in Arabic in the Middle East:

- **Real DOP**: enter each satellite's azimuth/elevation/SNR from your receiver; line-of-sight vectors in ENU + clock frame are built and `(HᵀH)⁻¹` is actually inverted for HDOP/VDOP/PDOP/TDOP/GDOP — no canned numbers.
- **RTK error budget**: your receiver spec (fixed mm + ppm × baseline) + DOP×σ geometry penalty + correction age + base position error (systematic, added directly), horizontal and vertical separately.
- **Go / No-Go verdict** with six transparent checks and a declared 0–100 readiness score (satellites 20 + PDOP 25 + horizontal target 25 + vertical target 15 + age 7 + sectors 8).
- Live constellation-coloured sky plot with elevation mask, error-budget chart, and accuracy-vs-baseline curve (0–50 km).
- Satellite CSV import, JSON/CSV report export, copyable summary, local save, full Arabic RTL / English LTR, and Sabouna AI 🔴 answering from your live data.

**Honestly:** Float (×5), fixed DGPS/Standalone planning values (400/600 and 2500/4000mm, baseline-independent), age-rate and σ factors are declared editable planning factors, not field measurement. Multipath, ionosphere and geoid are excluded — check on known control. The default sample is labelled synthetic.

### How to use
1. Copy each satellite's azimuth/elevation/SNR from your RTK receiver into the table, or import CSV (`name,constellation,azimuth,elevation,SNR`).
2. Set the elevation mask, baseline, receiver spec and accuracy target.
3. Read the dashboard and Go/No-Go verdict; try moving the base closer or changing the mask.
4. Export the report and ask Sabouna AI about any indicator.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المبرمج مرتضى / Programmer Mortada
