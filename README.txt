====================================================
مشروع متجر MADA STORE — PACK TECH 5 EN 1
====================================================

1. هيكل الملفات داخل المجلد:
mada-store/
├── index.html          (الصفحة الرئيسية واستمارة الطلب)
├── merci.html          (صفحة تأكيد نجاح الطلب)
├── netlify.toml        (إعدادات النشر على Netlify)
├── README.txt          (دليل التشغيل والنشر)
└── images/
    ├── m10.jpg         (سماعة BT Wireless M10)
    ├── elbaida.jpg     (شاحن مكتبي El Baida)
    ├── holder.jpg      (حامل هاتف مكتبي 360°)
    ├── charger-120w.jpg(علبة شحن 120W)
    ├── hoco-x123.jpg   (كابل 3 رؤوس)
    └── pack-main.jpg   (اختياري: صورة الباك الكامل عند إضافتها لاحقاً)

2. النشر على Netlify من هاتف Android:
- افتح https://app.netlify.com في متصفح Google Chrome.
- سجل الدخول أو أنشئ حساباً مجانياً.
- اضغط Add new site -> Deploy manually.
- ارفع مجلد mada-store أو ملف ZIP الخاص بالمشروع.

3. استقبال ومراجعة الطلبات:
- افتح موقعك في Netlify -> تبويب Forms -> mada-orders -> Submissions.
- يمكنك مراجعة الطلبات وتصديرها بصيغة CSV في أي وقت.

4. تفعيل إشعارات البريد الإلكتروني إلى aminekari1306@gmail.com:
- من لوحة الموقع في Netlify:
  Project configuration -> Notifications -> Emails and webhooks -> Form submission notifications.
- اضغط Add notification -> Email notification.
- اختر Event: New form submission.
- اختر Form: mada-orders.
- أدخل البريد: aminekari1306@gmail.com ثم احفظ.
