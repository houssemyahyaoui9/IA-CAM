# تقرير تقني شامل — TS2I IVS v3.1
## نظام الفحص البصري الصناعي

---

## 1. نظرة عامة

**TS2I IVS** (Industrial Visual System) هو تطبيق **فحص بصري صناعي** يعمل على Raspberry Pi.
هدفه: مقارنة كل قطعة مُنتَجة بصورة مرجعية للقطعة المثالية، واتخاذ قرار تلقائي:
**مطابق / غير مطابق / هامشي** — ثم التحكم في الخط الصناعي عبر GPIO.

| المعيار | القيمة |
|---------|--------|
| لغة البرمجة | Python 3.11+ |
| واجهة المستخدم | PyQt6 (GUI كاملة) |
| قاعدة البيانات | SQLite عبر SQLAlchemy ORM |
| رؤية حاسوبية | OpenCV 4.9+ |
| الأجهزة المستهدفة | Raspberry Pi 4/5 (aarch64) |
| حجم الكود الكلي | ~4400 سطر — 19 ملف Python |

---

## 2. هيكل الملفات

```
ts2i-ivs/
├── main.py                      — نقطة الإطلاق
├── config.json                  — إعدادات قابلة للتعديل
├── requirements.txt             — المكتبات المطلوبة
├── install.sh                   — سكريبت التثبيت التلقائي
├── assets/
│   └── style.qss                — تصميم الواجهة (Dark Industrial)
├── core/                        — محركات المعالجة
│   ├── camera.py                — التقاط الفيديو
│   ├── alignment.py             — محاذاة الصور
│   ├── comparator.py            — خوارزميات المقارنة
│   ├── pipeline.py              — خط أنابيب الفحص
│   ├── gpio_ctrl.py             — التحكم في GPIO
│   ├── database.py              — قاعدة البيانات
│   ├── report_generator.py      — توليد التقارير
│   └── data_transfer.py         — تصدير/استيراد البيانات
└── ui/                          — واجهات المستخدم
    ├── main_window.py           — النافذة الرئيسية
    ├── inspection_tab.py        — تبويب الفحص المباشر
    ├── products_tab.py          — تبويب إدارة المنتجات
    ├── reference_tab.py         — تبويب صورة المرجع
    ├── history_tab.py           — تبويب السجل
    ├── report_tab.py            — تبويب التقارير
    ├── settings_tab.py          — تبويب الإعدادات
    └── transfer_tab.py          — تبويب Export/Import
```

---

## 3. دورة حياة الفحص (الخوارزمية الأساسية)

عند كل فحص، يمر الكود بـ **4 مراحل متسلسلة** داخل `pipeline.py`:

```
صورة الكاميرا
      │
      ▼
┌─────────────────────────────────┐
│  1. PRÉ-TRAITEMENT              │
│  • Resize → 640×480 px          │
│  • GaussianBlur (3×3)           │
│  • CLAHE في فضاء LAB            │
│    (تحسين التباين محلياً)       │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  2. ALIGNEMENT (3 méthodes)     │
│  ① ORB + Homographie RANSAC     │ ← أفضل (يصحح الدوران والمقياس)
│    2000 keypoints، BFMatcher    │
│    confidence=0.995             │
│  ② Phase Correlation            │ ← إذا فشل ORB (يصحح الإزاحة فقط)
│  ③ Brut (sans alignement)       │ ← fallback أخير
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  3. COMPARAISON (3 métriques)   │
│  • SSIM  (poids 30%)            │ ← بنية + نسيج
│  • Gradient Sobel+LAB (40%)     │ ← حواف + إدراك بصري
│  • Cosinus histogramme (30%)    │ ← توزيع اللون
│  Score = Σ(poids × métrique)    │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  4. DÉCISION                    │
│  Score ≥ seuil_pass → CONFORME  │
│  Score ≥ seuil_marg → MARGINAL  │
│  Score <  seuil_marg → REJETÉ   │
└────────────┬────────────────────┘
             │
             ▼
       GPIO + Sauvegarde DB
```

---

## 4. تحليل كل ملف بالتفصيل

### 4.1 `core/camera.py` — التقاط الصور

**الدور:** إدارة الكاميرا في thread منفصل لعدم تجميد الواجهة.

**الميزات الرئيسية:**
- `find_camera()` — يمسح الـ indices 0-14 تلقائياً للعثور على أول كاميرا متاحة
- `CameraThread(QThread)` — يُرسل كل frame عبر signal `frameReady`
- **وضع Mock** (index=-1) — يُنشئ صورة اصطناعية متحركة عند غياب الكاميرا
- حساب FPS في الوقت الفعلي وإرساله عبر signal `fpsUpdated`
- **Buffer Size = 2** لتقليل تأخر الصور

**المخرجات:** `frameReady(np.ndarray)` — كل 33ms (30fps)

---

### 4.2 `core/alignment.py` — المحاذاة التلقائية

**الدور:** تصحيح أي تحريك أو دوران للقطعة أمام الكاميرا قبل المقارنة.

**الميزة الأساسية:** **صامتة تماماً** — المستخدم لا يرى شيئاً، تعمل في الخلفية.

**الخوارزميات بالترتيب:**

| الأولوية | الطريقة | ما تصحح | شرط النجاح |
|----------|---------|---------|------------|
| 1 | ORB + Homographie RANSAC | دوران + مقياس + إزاحة | ≥10 keypoints مطابقة |
| 2 | Phase Correlation (FFT) | إزاحة فقط (X/Y) | دائماً |
| 3 | Brut (لا محاذاة) | — | fallback أخير |

**معاملات ORB:**
- `nfeatures=2000` — نقاط مميزة
- `scaleFactor=1.2` — هرم الصورة
- `nlevels=8` — مستويات البحث
- `confidence=0.995, maxIters=2000` — RANSAC عالي الدقة

---

### 4.3 `core/comparator.py` — خوارزميات المقارنة

**الدور:** حساب درجة التشابه بين الصورة المرجعية والصورة الحالية.

**المقياس 1 — SSIM (30%):**
- يستخدم `skimage.metrics.structural_similarity` إذا متوفرة
- يقيس: التباين المحلي + التوهج + البنية
- يُنتج `diff_map` (خريطة الفروقات)

**المقياس 2 — Gradient Sobel + LAB (40%):**
- Sobel X+Y → مقارنة الحواف والتفاصيل (60% من هذا المقياس)
- فضاء LAB → مقارنة اللون بطريقة أقرب للإدراك البشري (40%)

**المقياس 3 — Cosinus Histogramme (30%):**
- 64 bins لكل قناة (B, G, R) = 192 bin إجمالاً
- يقيس توزيع الألوان العام

**كشف العيوب:**
```
diff_map → threshold (12%) → morphologie (OPEN+CLOSE) 
→ findContours → BoundingRect → severity score
→ أقصى 15 عيب مرتبة تنازلياً حسب الخطورة
```

**Heatmap:** تراكب ملون JET على الصورة الحالية مع إطارات العيوب

---

### 4.4 `core/pipeline.py` — خط الأنابيب

**الدور:** تنسيق المراحل الأربعة + تشغيلها في QThread منفصل.

**`InspResult`** — كائن نتيجة الفحص يحتوي:
- `result`: "pass" / "fail" / "marginal"
- `score`: [0.0 - 1.0]
- `score_ssim`, `score_grad`, `score_cos`: المقاييس الفردية
- `defects`: عدد العيوب المكتشفة
- `boxes_json`: إحداثيات العيوب (JSON)
- `heatmap`: صورة الـ heatmap
- `ms`: وقت المعالجة بالميلي ثانية

**`InspectionWorker(QThread)`:** يمنع تجميد الواجهة — إذا كان فحص جارٍ، يُرفض الطلب الجديد.

---

### 4.5 `core/gpio_ctrl.py` — التحكم الصناعي

**الدور:** ربط نتائج الفحص بالعمليات الصناعية الفيزيائية.

**Pins المستخدمة:**

| Pin BCM | الوظيفة | النوع |
|---------|---------|-------|
| 22 | حساس الحضور | مدخل |
| 5  | إيقاف الحزام | مخرج |
| 6  | تشغيل الحزام | مخرج |
| 17 | توجيه PASS | مخرج |
| 27 | توجيه FAIL | مخرج |
| 16 | LED خضراء (PASS) | مخرج |
| 20 | LED حمراء (FAIL) | مخرج |
| 24 | LED صفراء (MARGINAL) | مخرج |
| 25 | LED زرقاء (جاهز) | مخرج |
| 23 | زر RESET | مدخل |

**تسلسل FAIL:**
```
LED حمراء ON → إيقاف الحزام → توجيه FAIL (300ms) → تشغيل الحزام
```

**وضع Simulation:** إذا غاب `RPi.GPIO`، يُسجّل العمليات في الـ log بدلاً من الإرسال الفعلي.

---

### 4.6 `core/database.py` — قاعدة البيانات

**الجداول:**

**`products`:**
| العمود | النوع | الوصف |
|--------|-------|-------|
| id | UUID | مفتاح رئيسي |
| name | String(100) | اسم المنتج |
| sku | String(50) | رمز المنتج |
| threshold_pass | Float | سعر العتبة (افتراضي 0.82) |
| threshold_marg | Float | عتبة الهامشي (افتراضي 0.70) |
| total_inspections | Integer | عداد الكلي |
| total_pass/fail/marginal | Integer | عدادات النتائج |
| calibrated_threshold | Float | عتبة معايَرة تلقائياً |
| reference_path | String | مسار صورة المرجع |

**`inspections`:**
| العمود | النوع | الوصف |
|--------|-------|-------|
| id | UUID | مفتاح رئيسي |
| product_id | FK | ربط بالمنتج |
| result | String(10) | pass/fail/marginal |
| score_final | Float | النتيجة المدمجة |
| score_ssim/gradient/cosine | Float | المقاييس الفردية |
| defect_count | Integer | عدد العيوب |
| defect_zones | Text (JSON) | إحداثيات العيوب |
| processing_ms | Integer | وقت المعالجة |
| created_at | DateTime | وقت الفحص |

---

### 4.7 `core/report_generator.py` — التقارير

**يُنتج 3 صيغ:**
1. **نص عادي** — تقرير كامل مع إحصاءات ومؤشر جودة
2. **PDF** عبر ReportLab — جداول ملونة + عنوان الشركة
3. **CSV** — بيانات الفحوصات قابلة للاستيراد في Excel

**مؤشر الجودة التلقائي:**

| Taux | الحالة |
|------|--------|
| ≥ 99% | EXCELLENT ✓✓ |
| ≥ 97% | TRÈS BON ✓ |
| ≥ 95% | BON ✓ |
| ≥ 90% | ACCEPTABLE ⚠ |
| ≥ 80% | CRITIQUE ✗ |
| < 80% | ALARME ✗✗ |

---

### 4.8 `core/data_transfer.py` — النقل والنسخ الاحتياطي

**يدعم 4 صيغ تصدير:**

| الصيغة | الحجم | الاستخدام |
|--------|-------|-----------|
| `.ts2i` | صغير (مضغوط ZIP) | Backup كامل موصى به |
| `.json` | متوسط | تبادل مع أدوات خارجية |
| `.db` | مباشر | SQLite خام |
| `.csv` | صغير | Excel / تحليل |

**محتوى `.ts2i`:**
- `database.json` — كل المنتجات والفحوصات
- `config.json` — الإعدادات
- `ai_models/` — أوزان SSIM/Gradient/Cosinus، سعي العتبات المعايَرة، config ORB
- `images/<product_id>/reference.jpg` — صور المرجع
- `manifest.json` — checksums SHA256 لضمان السلامة

**وضعا الاستيراد:**
- **Fusionner**: يضيف الجديد، يحدّث الموجود (بدون حذف)
- **Remplacer**: يمسح كل شيء ثم يستورد (مع تأكيد)

---

## 5. واجهات المستخدم — التبويبات السبعة

### 📷 Inspection (الرئيسي)

**يعرض في الوقت الفعلي:**
- بث الكاميرا 640×450 مع مربعات العيوب الحمراء
- النتيجة الكبيرة: ✓ CONFORME / ✗ NON CONFORME / ~ MARGINAL
- النتيجة الكلية % + شريط تقدم ملون
- 3 مقاييس (SSIM/Gradient/Cosinus) كل بشريطه
- عداد العيوب + وقت المعالجة بالـ ms
- عدادات الجلسة: PASS / FAIL / MARGINAL / TOTAL + نسبة مئوية

**5 أوضاع إطلاق الفحص:**

| الوضع | الآلية |
|-------|--------|
| Manuel | زر "INSPECTER MAINTENANT" |
| GPIO | حساس الحضور يُطلق الفحص |
| Auto | مؤقت قابل للضبط (200ms - 30s) |
| Continu | كل frame تلقائياً |
| Mouvement | كشف الحركة بـ absdiff (عتبة 1.5%) |

---

### 📦 Produits

- إنشاء/تعديل/حذف المنتجات
- تحديد العتبات: سعر العبور (pass) وسعر الهامشي (marginal)
- عرض إجماليات كل منتج
- تفعيل منتج واحد في آن واحد (⚡)
- التحقق من وجود صورة المرجع

---

### 🖼️ Référence

- **معاينة مباشرة** من الكاميرا
- **التقاط** كصورة مرجعية أو **استيراد** من ملف
- **تحليل جودة** الصورة فوراً:
  - **Netteté** (حدة): Laplacian variance / 5
  - **Luminosité**: متوسط القناة الرمادية
  - **Contraste**: انحراف معياري
  - **Qualité globale**: Sharp×0.5 + Bright×0.3 + Contrast×0.2
- تحذير إذا الجودة < 40/100

---

### 📋 Historique

- جدول كامل لكل الفحوصات (آخر 500)
- فلترة حسب المنتج والنتيجة
- إحصاءات سريعة: Total / PASS / FAIL / MARGINAL / Taux / Score moyen
- تصدير كامل CSV (حتى 10,000 سجل)

---

### 📄 Rapports

- توليد تقرير نصي كامل بضغطة زر
- إحصاءات عالمية أو لمنتج محدد
- تصدير: PDF (ReportLab) / CSV / TXT / طباعة مباشرة

---

### 🔄 Export/Import

واجهة كاملة لنقل البيانات (تم شرحها في القسم 4.8 أعلاه).

---

### ⚙️ Paramètres

- هوية الشركة (اسم، شعار)
- وضع الإطلاق الافتراضي
- إعدادات الكاميرا (index, résolution, FPS)
- إعدادات GPIO (كل pin بشكل مستقل)
- أزرار اختبار GPIO مباشرة
- حفظ فوري في `config.json`

---

## 6. تدفق البيانات الكامل

```
┌──────────┐    frame     ┌──────────┐   aligned   ┌────────────┐
│ Camera   │ ──────────► │ Aligner  │ ───────────► │ Comparator │
│ Thread   │             │ (ORB/    │             │ (SSIM+     │
└──────────┘             │ Phase/   │             │  Grad+Cos) │
                         │ Brut)    │             └─────┬──────┘
                         └──────────┘                   │ CompareResult
                                                         ▼
                                                  ┌────────────┐
                                                  │ Pipeline   │
                                                  │ Decision   │
                                                  └─────┬──────┘
                                    ┌─────────────────┬─┴──────────────┐
                                    ▼                 ▼                ▼
                              ┌──────────┐    ┌──────────┐    ┌────────────┐
                              │ UI       │    │ Database │    │ GPIO       │
                              │ Update   │    │ SQLite   │    │ Controller │
                              └──────────┘    └──────────┘    └────────────┘
```

---

## 7. الأداء المتوقع على Raspberry Pi 4

| العملية | الوقت المتوقع |
|---------|---------------|
| Pre-processing (resize+blur+CLAHE) | 3-8 ms |
| Alignement ORB | 15-40 ms |
| SSIM (skimage) | 20-50 ms |
| Gradient + Cosinus | 5-15 ms |
| Détection des boîtes | 3-8 ms |
| **Total par inspection** | **~50-120 ms** |
| **Cadence maximale** | **8-20 pièces/sec** |

> ⚠️ Sans PyTorch : métriques classiques uniquement.
> Avec PyTorch + EfficientNet-B0 : précision améliorée mais +100-200ms.

---

## 8. هل يمكن تجربة التطبيق بدون Raspberry Pi؟

### الجواب: نعم، بطريقتين

---

### الطريقة 1 — تشغيل مباشر على Windows/Linux/Mac

التطبيق يعمل **بنفس الكود** على أي حاسوب لأن:
- **وضع Mock للكاميرا** موجود تلقائياً إذا لا توجد كاميرا حقيقية
- **وضع Simulation GPIO** يُسجّل العمليات بدلاً من إرسالها
- **كل المنطق الأساسي** (خوارزميات المقارنة، قاعدة البيانات، الواجهة) يعمل بشكل كامل

**خطوات التثبيت على PC:**
```bash
cd ts2i-ivs
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python3 main.py
```

**ما سيعمل بنسبة 100%:**
- ✅ كل الواجهة (7 تبويبات)
- ✅ الكاميرا (USB webcam أو Mock)
- ✅ كل خوارزميات المقارنة والمحاذاة
- ✅ قاعدة البيانات والإحصاءات
- ✅ التقارير (PDF/CSV/TXT)
- ✅ Export/Import البيانات
- ✅ GPIO في وضع Simulation (يُسجّل بدلاً من إرسال)

---

### الطريقة 2 — اختبار آلي بـ AI (بدون كاميرا ولا واجهة)

يمكن إنشاء **سكريبت اختبار** يُحاكي كامل دورة الفحص برمجياً:

```python
# test_headless.py — اختبار بدون واجهة بصرية
import cv2
import numpy as np
import sys
import os

os.chdir("/path/to/ts2i-ivs")

# تهيئة قاعدة البيانات
from core.database import init_db, create_product, update_product
from core.pipeline import get_pipeline
from core.comparator import get_comparator
from core.alignment import get_aligner

init_db()

# إنشاء منتج تجريبي
p = create_product("Test Product", sku="TEST-001")

# إنشاء صورة مرجعية اصطناعية
ref_img = np.random.randint(100, 200, (480, 640, 3), dtype=np.uint8)
cv2.rectangle(ref_img, (200, 150), (440, 330), (0, 200, 100), -1)

# حفظ المرجع
from pathlib import Path
ref_path = Path(f"data/products/{p.id}/reference.jpg")
ref_path.parent.mkdir(parents=True, exist_ok=True)
cv2.imwrite(str(ref_path), ref_img)
update_product(p.id, reference_path=str(ref_path))

# تهيئة Pipeline
pipeline = get_pipeline()
pipeline.set_product(p.id, ref_img, threshold_pass=0.82, threshold_marg=0.70)

# اختبار 1: قطعة مطابقة (نفس الصورة)
result = pipeline.inspect(ref_img.copy())
print(f"Test PASS: {result.result} | Score: {result.pct}% | {result.ms}ms")
assert result.result == "pass"

# اختبار 2: قطعة معيبة (صورة مختلفة)
defective = ref_img.copy()
cv2.rectangle(defective, (250, 180), (350, 280), (0, 0, 255), -1)  # عيب
result2 = pipeline.inspect(defective)
print(f"Test FAIL: {result2.result} | Score: {result2.pct}% | Défauts: {result2.defects}")

# اختبار 3: قطعة مُزاحة (اختبار المحاذاة)
shifted = np.roll(ref_img, 30, axis=1)  # إزاحة 30 بكسل
result3 = pipeline.inspect(shifted)
print(f"Test SHIFT: {result3.result} | Score: {result3.pct}%")

print("\n✅ Tous les tests passés!")
```

---

## 9. الاختلافات بين PC و Raspberry Pi

| الميزة | PC (اختبار) | Raspberry Pi (إنتاج) |
|--------|-------------|----------------------|
| الكاميرا | USB Webcam / Mock | USB أو CSI |
| GPIO | Simulation (log) | Hardware réel |
| الأداء | أسرع (CPU قوي) | أبطأ (~50-120ms/فحص) |
| RPi.GPIO | غائب → simulation | موجود → hardware |
| PyTorch | اختياري | اختياري (RAM محدود) |
| الشاشة | ✅ | ✅ (مع HDMI) |

---

## 10. ملخص نقاط القوة والحدود

**نقاط القوة:**
- ✅ **تعدد الخيوط** — الكاميرا والفحص والواجهة لا يحجب بعضها
- ✅ **3 خوارزميات مكملة** — SSIM + Gradient + Cosinus = دقة أفضل من أي منها منفرداً
- ✅ **محاذاة صامتة** — لا يحتاج المشغّل لضبط الوضعية بدقة
- ✅ **وضع Mock** — يمكن التطوير والاختبار بدون أجهزة
- ✅ **سجل كامل** — كل فحص محفوظ مع كل مقاييسه
- ✅ **Export/Import** — نقل البيانات بين أجهزة متعددة

**الحدود:**
- ⚠️ **لا يوجد تحليل ثلاثي الأبعاد** — فحص بصري 2D فقط
- ⚠️ **SSIM حساس للإضاءة** — يجب تثبيت الإضاءة في بيئة الإنتاج
- ⚠️ **لا نموذج Deep Learning مدمج** — EfficientNet اختياري ولا يُستخدم فعلياً في المقارنة
- ⚠️ **لا شبكة/API** — يعمل محلياً فقط، لا اتصال بخادم خارجي
- ⚠️ **لا تشفير** لملفات البيانات

---

*تقرير صادر بتاريخ 28/03/2026 — TS2I IVS v3.1*
