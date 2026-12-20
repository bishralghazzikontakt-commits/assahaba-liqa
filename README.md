# مسجد الصحابة – التسجيل والتذاكر

- `site/index.html`: صفحة التسجيل والتذكرة
- `site/door.html`: مسح التذاكر عند الباب (برمز المنظمين)
- `site/admin.html`: الأعداد والتنزيل والحذف (برمز المسؤول)
- `site/config.js`: اسم اللقاء والتاريخ والوقت والمكان وفترة التسجيل
- `netlify/functions/liqa.mjs`: الخادم (Netlify Functions + Netlify Blobs)

## متغيرات البيئة في Netlify (لا تُكتب في الكود)
- `LIQA_DOOR_PIN`: رمز منظمي الباب (٦ أرقام على الأقل)
- `LIQA_ADMIN_PIN`: رمز المسؤول (أطول)
