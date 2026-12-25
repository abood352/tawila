<div align="center">

# طاولة · Tawila

**Restaurant host system: reservations, floor plan and waitlist**

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/#demo/tawila) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `CSS Modules` · `SVG`

<img src="docs/cover.webp" alt="Tawila screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**حجز المطاعم وقائمة الانتظار** · 2026

واجهة تفاعلية لمضيف المطعم تدير حجوزات الليلة في دفتر وخط زمني، وتعرض حالة كل طاولة على مخطط الصالة مع قائمة الانتظار وملفات الضيوف. تبدأ ببيانات وهمية ويمكن فتح ليلة فارغة، وطباعة الكشف أو تنزيله CSV.

**المشكلة:** يعتمد المضيف على الورق والذاكرة، فتضيع معلومات الحساسية وتُعلن مدد انتظار غير دقيقة وتبقى طاولات محجوزة لضيوف لم يحضروا.

**الحل:** مكان واحد يجمع الحجوزات وحالة الطاولات ومؤقتاتها، وتقدير للانتظار مبني على الطاولات الحالية، وتنبيه للمتأخرين مع تسجيل الغياب.

### أبرز المزايا

- مخطط صالة حي يوضح الطاولات الفارغة والمحجوزة والمشغولة والمتجاوزة وقيد التنظيف
- إجلاس الحجوزات وضيوف الانتظار مع إبراز الطاولات المناسبة، ونقل الضيوف بين الطاولات
- مؤقت لكل طاولة يمكن إيقافه وتمديده
- قائمة انتظار بمدة مقدرة ورسالة جاهزة للضيف تُنسخ أو تُفتح في واتساب
- ملف للضيف بالحساسية والملاحظات، وكشف لليلة يُطبع أو يُنسخ أو يُنزّل CSV

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build to dist/
```

An interactive prototype from my portfolio. Demo data is generated in the browser and saved to localStorage only.


---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
