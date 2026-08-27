# 🌐 Enterprise Software Suite Showcase Portal (GitHub Pages)

بوابة عروض ودراسات الأنظمة المؤسسية المتكاملة المجهزة للنشر الفوري عبر **GitHub Pages**.

---

## 📂 هيكلية المشروع (Project Structure)

```text
Marketing/
├── .github/
│   └── workflows/
│       └── deploy.yml        # مسار النشر التلقائي عبر GitHub Actions
├── Factory/
│   └── showcase.html         # 1. نظام إدارة ومتابعة إنتاج مصانع الملابس
├── Market/
│   └── showcase.html         # 2. نظام نقاط البيع وإدارة المخزون Market-POS
├── Al-Asel/
│   └── index.html            # 3. نظام الأصيل لإدارة المبيعات والعملاء
├── Universty/
│   └── index.html            # 4. نظام إدارة الحضور والغياب الأكاديمي BATU
├── 404.html                  # صفحة التوجيه المخصصة عند الأخطاء
├── .nojekyll                 # تعطيل معالجة Jekyll في GitHub Pages
├── index.html                # البوابة الرئيسية الجامعة لكافة الأنظمة
└── README.md                 # دليل الإعداد والتشغيل
```

---

## 🚀 كيفية تفعيل وتشغيل الموقع عبر GitHub Pages

### الخيار 1: النشر التلقائي عبر GitHub Actions (موصى به)
1. قم برفع المجلد إلى مستودعك على GitHub:
   ```bash
   git init
   git add .
   git commit -m "feat: setup enterprise showcase portal for GitHub Pages"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO_NAME>.git
   git push -u origin main
   ```
2. ادخل إلى إعدادات المستودع **Settings** > **Pages** داخل GitHub.
3. في قسم **Build and deployment** اختر:
   - **Source:** `GitHub Actions`
4. سيتكفل الـ Workflow المدمج بالنشر التلقائي الفوري.

---

### الخيار 2: النشر الكلاسيكي من الفرع (Deploy from a branch)
1. في إعدادات المستودع **Settings** > **Pages**.
2. في قسم **Build and deployment** اختر:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` (أو `master`) / `/ (root)`
3. اضغط **Save**.

---

## 🔗 الروابط المباشرة للأنظمة بعد النشر (Live URLs)

* 🏛️ **البوابة الرئيسية (Hub):** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`
* 🧵 **نظام مصانع الملابس:** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/Factory/showcase.html`
* 🛒 **نظام نقاط البيع Market-POS:** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/Market/showcase.html`
* 📈 **نظام الأصيل للمبيعات:** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/Al-Asel/index.html`
* 🎓 **نظام حضور الجامعات BATU:** `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/Universty/index.html`
