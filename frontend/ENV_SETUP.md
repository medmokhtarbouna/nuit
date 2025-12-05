# إعداد متغيرات البيئة (Environment Variables)

## ملف .env

أنشئ ملف `.env` في مجلد `frontend/` مع المحتوى التالي:

```env
# API Base URL
# للتطوير المحلي:
VITE_API_URL=http://localhost:8000/api

# للإنتاج (Render):
# VITE_API_URL=https://your-backend.onrender.com/api
```

## ملاحظات مهمة

1. **Vite** يستخدم البادئة `VITE_` لجميع متغيرات البيئة
2. بعد إنشاء أو تعديل ملف `.env`، يجب إعادة تشغيل خادم التطوير
3. ملف `.env` يجب أن يكون في `.gitignore` (لا يتم رفعه إلى Git)

## للتحقق

بعد إعداد ملف `.env` وإعادة تشغيل الخادم، يمكنك التحقق من أن المتغير تم تحميله بشكل صحيح من خلال فتح Console في المتصفح وكتابة:

```javascript
console.log(import.meta.env.VITE_API_URL)
```

## للإنتاج على Render

عند نشر الفرونت إند على Render أو أي منصة أخرى:

1. أضف متغير البيئة `VITE_API_URL` في إعدادات المشروع
2. قم بتعيينه إلى URL الباك إند الخاص بك
3. أعد بناء المشروع

