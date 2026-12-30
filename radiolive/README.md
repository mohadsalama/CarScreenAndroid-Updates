# تحديثات تطبيق «إذاعات مباشرة» · RadioLive updates

- `version.json`: رقم أحدث إصدار. يقرؤه التطبيق عند التشغيل وكل ٦ ساعات.
- `app.html`: كود التطبيق (واجهة واحدة لشاشات LG وأجهزة أندرويد). ملفات الأذان والصور داخل التطبيق المثبّت وليست هنا.

To publish an update: edit `app.html`, raise `APPV` inside it and `code` in `version.json` to the same number.
