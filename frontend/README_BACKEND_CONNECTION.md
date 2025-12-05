# 🔗 ربط الفرونت إند مع الباك إند - دليل سريع

## ✅ ما تم إنجازه

تم تحديث الفرونت إند للاتصال بالباك إند الجديد (Node.js + Express):

1. ✅ تحديث `API_BASE_URL` لاستخدام متغيرات البيئة
2. ✅ تحديث جميع روابط الصور لاستخدام `API_BASE_URL` الديناميكي
3. ✅ تحديث رسائل الخطأ لتكون ديناميكية
4. ✅ إضافة `.env` إلى `.gitignore`

## 🚀 البدء السريع

### الخطوة 1: إعداد ملف البيئة

أنشئ ملف `.env` في مجلد `frontend/`:

```bash
cd frontend
echo "VITE_API_URL=http://localhost:8000/api" > .env
```

أو أنشئه يدوياً:

```env
# frontend/.env
VITE_API_URL=http://localhost:8000/api
```

### الخطوة 2: تشغيل الباك إند

```bash
cd backend
npm install
# إعداد .env مع DATABASE_URL و JWT_SECRET
npm run prisma:generate
npx prisma migrate dev --name init
npm run dev
```

✅ الباك إند يعمل على: `http://localhost:8000`

### الخطوة 3: تشغيل الفرونت إند

```bash
cd frontend
npm install
npm run dev
```

✅ الفرونت إند يعمل على: `http://localhost:8080`

## 🧪 اختبار الربط

1. افتح `http://localhost:8080` في المتصفح
2. جرب تسجيل الدخول أو إنشاء حساب جديد
3. افتح Developer Tools (F12) → Network tab
4. تحقق من أن الطلبات تذهب إلى `http://localhost:8000/api`

## 📝 ملاحظات مهمة

### للتطوير المحلي:
```env
VITE_API_URL=http://localhost:8000/api
```

### للإنتاج (Render):
```env
VITE_API_URL=https://your-backend.onrender.com/api
```

⚠️ **مهم**: بعد تعديل ملف `.env`، يجب إعادة تشغيل خادم التطوير!

## 🔧 حل المشاكل الشائعة

### المشكلة: "Cannot connect to server"
**الحل**: 
- تأكد من أن الباك إند يعمل
- تحقق من `VITE_API_URL` في `.env`
- أعد تشغيل خادم التطوير

### المشكلة: CORS Error
**الحل**: 
- تأكد من أن `CORS_ORIGIN` في الباك إند مضبوط على `*` أو URL الفرونت إند

### المشكلة: 401 Unauthorized
**الحل**: 
- تحقق من أن JWT tokens يتم حفظها في localStorage
- تأكد من أن `JWT_SECRET` في الباك إند صحيح

## 📚 الملفات المحدثة

- ✅ `frontend/src/lib/api.ts` - يستخدم `import.meta.env.VITE_API_URL`
- ✅ `frontend/.gitignore` - تم إضافة `.env`

## 🎯 الخطوات التالية

1. ✅ إنشاء ملف `.env` في `frontend/`
2. ✅ تشغيل الباك إند
3. ✅ تشغيل الفرونت إند
4. ✅ اختبار الوظائف الأساسية

---

**جاهز للاستخدام! 🎉**

