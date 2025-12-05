# دليل ربط الفرونت إند مع الباك إند

## ✅ تم تحديث الكود

تم تحديث ملف `src/lib/api.ts` لاستخدام متغيرات البيئة بدلاً من URL ثابت.

## 📝 خطوات الإعداد

### 1. إنشاء ملف `.env`

أنشئ ملف `.env` في مجلد `frontend/` مع المحتوى التالي:

```env
VITE_API_URL=http://localhost:8000/api
```

### 2. للتطوير المحلي

إذا كان الباك إند يعمل على `http://localhost:8000`:

```env
VITE_API_URL=http://localhost:8000/api
```

### 3. للإنتاج (Render)

عند نشر الباك إند على Render، استخدم URL الخاص به:

```env
VITE_API_URL=https://your-backend.onrender.com/api
```

## 🚀 التشغيل

### 1. تشغيل الباك إند

```bash
cd backend
npm install
# إعداد .env مع DATABASE_URL و JWT_SECRET
npm run prisma:generate
npx prisma migrate dev --name init
npm run dev
```

الباك إند سيعمل على: `http://localhost:8000`

### 2. تشغيل الفرونت إند

```bash
cd frontend
npm install
# إنشاء ملف .env مع VITE_API_URL
npm run dev
```

الفرونت إند سيعمل على: `http://localhost:8080` (أو البورت المحدد)

## ✅ التحقق من الربط

1. افتح المتصفح على `http://localhost:8080`
2. افتح Developer Tools (F12)
3. اذهب إلى Console
4. جرب تسجيل الدخول أو إنشاء حساب جديد
5. تحقق من Network tab لرؤية الطلبات للباك إند

## 🔍 حل المشاكل

### خطأ: "Cannot connect to server"

- تأكد من أن الباك إند يعمل على `http://localhost:8000`
- تحقق من ملف `.env` في الفرونت إند
- أعد تشغيل خادم التطوير بعد تعديل `.env`

### خطأ: CORS

- تأكد من أن الباك إند يسمح بـ CORS من الفرونت إند
- تحقق من إعدادات `CORS_ORIGIN` في `.env` الخاص بالباك إند

### خطأ: 401 Unauthorized

- تحقق من أن JWT tokens يتم حفظها بشكل صحيح
- تأكد من أن `JWT_SECRET` في الباك إند صحيح

## 📋 Checklist

- [ ] ملف `.env` موجود في `frontend/` مع `VITE_API_URL`
- [ ] الباك إند يعمل على `http://localhost:8000`
- [ ] الفرونت إند يعمل على `http://localhost:8080`
- [ ] تم اختبار تسجيل الدخول
- [ ] تم اختبار إنشاء إعلان جديد
- [ ] الصور تظهر بشكل صحيح

