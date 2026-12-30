# LAB 62 — Lighting & Illumination Engineering Lab
# مختبر هندسة الإضاءة والإنارة

**المطور مرتضى / Developer Mortada · Developer: MURTAZA**
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة: https://murtaza-omr.github.io/lab-lighting-illumination-engineering/
- Unified labs platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
- Mortada Platform / منصة المطور مرتضى: https://murtaza-omr.github.io/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-lighting-illumination-engineering

## English

An interactive, bilingual (Arabic RTL / English) university lab that computes for real in your browser:

1. **Photometry & workplane grid** — point illuminance E = Σ I·cosθ/d² (inverse-square + cosine) from a regular luminaire layout at a constant entered intensity, a live 20×12 workplane heatmap with Eavg/Emin/Emax/U0, efficacy Φ/P, approximate source luminance I/A and reflected exitance ρ·Eavg. Defaults: 3×6 layout, I = 600 cd, h = 2.2 m in a 10×6 m room → point 608 lux, grid average 467 lux, U0 0.538.
2. **Lumen (zonal cavity) method** — RCR = 5h(L+W)/(L·W), CU interpolated from a **simplified editable table** (labelled: not manufacturer photometry), N = E·A/(Φ·CU·LLF), achieved illuminance and an approximate spacing check. Defaults: RCR 2.933, CU 0.555, 17 luminaires required for 500 lux, 533 lux achieved with 18 installed.
3. **Daylighting** — window-to-wall ratio, average daylight factor by the labelled simplified BRE approximation DF = (τ·Aw·θ)/(A·(1−ρ²)), interior daylight at your exterior level, and autonomy-lite/dimming savings from a labelled synthetic sinusoidal profile. Defaults: WWR 37.5%, DF 3.27%, 327 lux at 10,000 lux exterior, autonomy-lite 79%.
4. **Color & quality** — entered CCT/CRI with an editable second lamp, labelled simplified Planckian chromaticity (2200–6500 K), flicker percent and flicker index for sine/square/triangle waveforms, and an explicitly labelled simplified UGR estimate (not a standards calculation). Defaults: 4000 K, CRI 85, flicker 30% / index 0.095, UGR estimate 23.2.
5. **Energy, controls & retrofit** — LPD, annual kWh/cost/CO₂ with your schedule, occupancy/daylight factors, tariff and emission factor (labelled input-dependent), old-vs-new saving, simple payback and labelled simplified NPV-lite. Defaults: LPD 10.8 W/m², 1101.6 kWh/yr, $165/yr, payback 5.97 yr.
6. **Street & emergency lighting** — point-by-point road grid between two poles (constant entered intensity, labelled simplified), U0/U1, labelled simplified threshold increment, and labelled simplified emergency battery capacity/duration. Defaults: road average 26.5 lux, U0 0.388, required battery 11.03 Ah for 3 h.
7. **Strict survey CSV** — grid `x_m,y_m,lux` or hourly `hour,lux`; strict rejection with line numbers (wrong header, formula/non-numeric cells, stray spaces, blank lines, extra columns, duplicates, out-of-range, >5000 rows), no silent normalization; mean/min/max/U0/U1/% below target or hourly autonomy. Labelled synthetic sample included.

A live 14-indicator dashboard with animated charts and an event log sits at the top, and Sabouna AI answers questions about your current data locally (general questions go to the Sabouna assistant endpoint; no API key is ever requested). CSV/JSON export carries units and a labelled source per row.

**Honest limits:** educational only — not a lighting design, not a compliance certification (EN 12464 or otherwise), and no manufacturer IES photometry is used. Simplified CU/UGR/daylight/economics models are labelled in place; see `docs/MODEL_NOTES.md`.

### How to use
1. Open the preview link; the labelled synthetic CSV sample loads with the dashboard.
2. Edit any input in the seven sections — all 14 indicators, results and charts update instantly; invalid inputs clear their results instead of showing stale values.
3. Paste or load survey CSV with the exact header for your mode and press Analyze; read the line-numbered error if it is rejected.
4. Export results as CSV/JSON from the dashboard, and ask Sabouna AI about your current values.
5. Toggle Arabic/English with the language button; the whole interface, dashboard and assistant follow.

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي) يحسب فعلياً في متصفحك:

1. **القياس الضوئي وشبكة مستوى العمل** — إضاءة نقطة E = Σ I·cosθ/d² (تربيع عكسي × جيب تمام) من ترتيب منتظم بشدة ثابتة تدخلها، خريطة حرارية حية 20×12 مع المتوسط/الأدنى/الأقصى/U0، فعالية Φ/P، نصوع مصدر تقريبي I/A ومخرجية منعكسة ρ·Eavg. افتراضياً: ترتيب 3×6، ‏I = 600 cd، ‏h = 2.2 m في غرفة 10×6 m ← نقطة 608 lux، متوسط شبكة 467 lux، ‏U0 ‏0.538.
2. **طريقة اللومن (التجويف المنطقي)** — ‏RCR = 5h(L+W)/(L·W)، ‏CU باستيفاء من **جدول مبسّط قابل للتحرير** (موسوم: ليس بيانات مصنّع)، ‏N = E·A/(Φ·CU·LLF)، إضاءة محققة وفحص تباعد تقريبي. افتراضياً: RCR ‏2.933، ‏CU ‏0.555، مطلوب 17 وحدة لهدف 500 lux، والمحققة 533 lux بـ18 مركّبة.
3. **ضوء النهار** — نسبة نافذة للجدار، عامل ضوء نهار متوسط بتقريب BRE المبسّط الموسوم DF = (τ·Aw·θ)/(A·(1−ρ²))، ضوء داخلي عند مستواك الخارجي، واستقلالية مبسّطة وتوفير تعتيم من ملف جيبي اصطناعي موسوم. افتراضياً: WWR ‏37.5٪، ‏DF ‏3.27٪، ‏327 lux عند 10000 lux خارجياً، استقلالية 79٪.
4. **اللون والجودة** — CCT/CRI تدخلهما مع مصباح ثانٍ قابل للتحرير، إحداثيات بلانكيان مبسّطة موسومة (2200–6500 K)، نسبة ومؤشر وميض لموجات جيبية/مربعة/مثلثة، وتقدير UGR مبسّط موسوم صراحة (ليس حساباً معيارياً). افتراضياً: 4000 K، ‏CRI ‏85، وميض 30٪/مؤشر 0.095، تقدير UGR ‏23.2.
5. **الطاقة والتحكم والتحديث** — LPD، طاقة/كلفة/CO₂ سنوية بجدولك وعوامل الإشغال/ضوء النهار وتعريفتك وعامل انبعاثك (موسومة كمعتمدة على المدخل)، توفير قديم مقابل جديد، استرداد بسيط وNPV-lite مبسّط موسوم. افتراضياً: LPD ‏10.8 W/m²، ‏1101.6 kWh/سنة، 165 $/سنة، استرداد 5.97 سنة.
6. **إنارة الشوارع والطوارئ** — شبكة طريق نقطة-بنقطة بين عمودين (شدة ثابتة تدخلها، مبسّط موسوم)، U0/U1، زيادة عتبة مبسّطة موسومة، وسعة/مدة بطارية طوارئ مبسّطة موسومة. افتراضياً: متوسط طريق 26.5 lux، ‏U0 ‏0.388، بطارية مطلوبة 11.03 Ah لثلاث ساعات.
7. **قياسات CSV صارمة** — شبكة `x_m,y_m,lux` أو ساعية `hour,lux`؛ رفض صارم بأرقام أسطر (ترويسة خاطئة، صيغ/قيم غير رقمية، فراغات زائدة، أسطر فارغة، أعمدة زائدة، تكرار، خارج الحدود، أكثر من 5000 صف) بلا تطبيع صامت؛ متوسط/أدنى/أقصى/U0/U1/نسبة دون الهدف أو استقلالية ساعية. عيّنة اصطناعية موسومة مرفقة.

لوحة 14 مؤشراً حية برسوم متحركة وسجل أحداث في الصدارة، وصابونة AI تجيب عن بياناتك الحالية محلياً (الأسئلة العامة تذهب لنقطة مساعد صابونة؛ لا يُطلب مفتاح API أبداً). تصدير CSV/JSON يحمل الوحدات ومصدراً موسوماً لكل صف.

**حدود صريحة:** تعليمي فقط — ليس تصميم إضاءة ولا شهادة مطابقة (EN 12464 أو غيرها)، ولا بيانات فوتومترية IES من مصنّع. النماذج المبسّطة (CU/UGR/ضوء نهار/اقتصاد) موسومة في مكانها؛ راجع `docs/MODEL_NOTES.md`.

### طريقة الاستخدام
1. افتح رابط المعاينة؛ تُحمَّل العيّنة الاصطناعية الموسومة مع اللوحة.
2. عدّل أي مدخل بالأقسام السبعة — تتحدث المؤشرات الـ14 والنتائج والرسوم فوراً؛ المدخل غير الصالح يفرّغ نتائجه بدل عرض قيم قديمة.
3. الصق أو حمّل CSV بالترويسة الدقيقة لوضعك واضغط تحليل؛ واقرأ خطأ رقم السطر إن رُفض.
4. صدّر النتائج CSV/JSON من اللوحة، واسأل صابونة AI عن قيمك الحالية.
5. بدّل العربية/الإنجليزية بزر اللغة؛ تتبعه الواجهة واللوحة والمساعد كاملة.

## Contact / التواصل

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

License: MIT (see `LICENSE`). Educational only — not a lighting design or compliance certification.
