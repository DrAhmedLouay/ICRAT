# 🏗️ Iraqi Construction Risk Assessment & Decision Support Platform (ICRAT 2.0)
## المنصة الهندسية المتكاملة لتقييم المخاطر والمطالبات وإدارة تعارضات الـ BIM وتلكؤ المشاريع الإنشائية في العراق

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://icrat-iraq.streamlit.app)
[![ISO Standard](https://img.shields.io/badge/ISO-31000%3A2018%20%7C%2019650-blue.svg)](https://www.iso.org)
[![FIDIC Compliance](https://img.shields.io/badge/Contracts-FIDIC%20%26%20Iraq%20General%20Conditions-green.svg)](https://fidic.org)
[![Author](https://img.shields.io/badge/Author-Dr%20Ahmed%20Louay%20Ahmed-darkblue.svg)](https://github.com/DrAhmedLouay)

---

### 🌐 رابط المنصة المباشر على السحابة (Live Cloud Deployment)
**[https://icrat-iraq.streamlit.app](https://icrat-iraq.streamlit.app)**

---

### 🌟 الميزات الرئيسية للمنصة (Key Features)

1. **محرك المحاكاة الكمية للوقت والتكلفة (QSRA & QCRA)**:
   - محاكاة مونت كارلو (Monte Carlo Simulation) حتى 5,000 تكرار مع دعم توزيعات (Beta-PERT, Triangular, Normal, Uniform).
   - استخراج منحنيات التوزيع التراكمي (S-Curves) وحساب مواعيد وميزانيات الثقة ($P_{10}, P_{50}, P_{80}, P_{90}$).
   - احتساب احتياطي الطوارئ الزمني والمالي (Contingency Reserves) ومخطط الإعصار (Tornado Chart) لتحليل الحساسية.

2. **عارض النماذج ثلاثية الأبعاد التفاعلي (3D/4D BIM WebGL Viewer & IFC Parser)**:
   - عارض مدمج سريع يقرأ ملفات **OpenBIM IFC** ونماذج **Navisworks XML/CSV**.
   - فحص تعارضات التخصصات (MEP vs Structural vs Architectural) مع حساب عمق الاختراق بالملم ($d_{\text{penetration}}$).

3. **مصفوفة القرارات الهندسية والتنسيق (ISO 31000:2018 Coordination Hub)**:
   - تصنيف التعارضات وفق المجالات الخمسة لمعيار ISO 31000 (التصميمي، مقاولو الموقع، أصحاب المصلحة، سلاسل الإمداد، تدفق المعلومات).
   - مؤشر الأولوية المركب الذكي ($\Psi$) استناداً إلى نماذج (Bitaraf 2024 & Borkowski 2026).
   - الربط اللحظي مع شبكة الأنشطة والمسار الحرج لجدول **Primavera P6**.

4. **محرك مطالبات التمديد الزمني والتعويضات المالية (EOT & FIDIC Claims Engine)**:
   - تحليل وتصنيف أحداث التأخير وفق بروتوكول **SCL Delay Protocol** (تأخيرات المالك، المقاول، التأخير المتزامن، القوة القاهرة).
   - حساب فترات التمديد المبررة وغرامات التأخير والمصاريف اليومية غير المباشرة (Daily Overhead).

5. **المستشار الذكي ومولد المخاطبات الرسمية (AI Contract Copilot)**:
   - صياغة خطابات إنذار ومطالبات تمديد ورسائل رسمية مستندة إلى بنود *الشروط العامة لمقاولات أعمال الهندسة المدنية العراقية* وفيديك.

6. **قاعدة البيانات المركزية ونظام الصلاحيات والعمل التشاركي (Team RBAC & Central DB)**:
   - إدارة المشاريع متعددة الإصدارات ($v_1, v_2, ...$).
   - 6 أدوار هندسية معتمدة: (مدير النظام والـ PMO، مدير المخاطر، منسق BIM، مهندس التخطيط، مستشار العقود، المدقق الوزاري).
   - سجل التدقيق والنشاطات التشاركية الحية (Live Audit Trail).

7. **حزم النسخ الاحتياطي المشفرة محلياً (.icrat Project Snapshot)**:
   - تصدير واسترجاع حزمة المشروع الكاملة بنقرة زر واحدة دون الاعتماد على خوادم خارجية.

---

### 🚀 تشغيل المنصة محلياً (Local Setup)

```bash
# 1. استنساخ المستودع
git clone https://github.com/DrAhmedLouay/ICRAT.git
cd ICRAT

# 2. تثبيت المتطلبات
pip install -r requirements.txt

# 3. تشغيل المنصة
streamlit run app.py
```

---

### 👨‍💼 المؤلف والمطور (Author & Developer)
**Dr Ahmed Louay Ahmed**  
- دكتوراه في إدارة المخاطر الإنشائية ونمذجة معلومات البناء والذكاء الاصطناعي (BIM & AI).
- GitHub: [@DrAhmedLouay](https://github.com/DrAhmedLouay)

