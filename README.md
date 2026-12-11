# المذاق الملكي

موقع مخبز **المذاق الملكي** — مخبوزات وحلويات طازة، فرع واحد في **مغاغة، المنيا**.

عربي بالكامل، اتجاه RTL، ومبني mobile-first بـ Next.js (App Router) وTailwind CSS.

## الموقع

- `/` الصفحة الرئيسية: هيرو، الأكثر مبيعًا، الأقسام، قصة المخبز، توقيت الخبز، آراء العملاء
- `/menu` المنيو مع بحث وفلاتر وترتيب فوري (`?cat=bread|pastry|baqsamat|sweets|gateaux|honey`)
- `/product/[id]` صفحة المنتج: المكونات، الوزن، السعرات، الحجم والإضافات والكمية
- `/checkout` إتمام الطلب: توصيل داخل مغاغة أو استلام من الفرع، والطلب بيتبعت على واتساب
- `/track` تتبع الطلب برقمه عبر مراحل التحضير

السلة محفوظة في `localStorage`. بيانات المنتجات والأقسام والأسعار في `lib/data.ts`.

## التشغيل

```bash
npm install
npm run dev
```

افتح <http://localhost:3000>.

## البناء

```bash
npm run build
npm start
```

## Firebase

المشروع مربوط بـ Firebase (Firestore) لتسجيل الطلبات. إعدادات الويب تُقرأ من متغيرات البيئة:

```
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

لو المتغيرات مش موجودة، الموقع بيفضل شغال عادي وبيتخطى تسجيل الطلب في Firestore. الكود في `lib/firebase.ts`.

## الهوية

ألوان العلامة: `#EFD7A7` · `#C37960` · `#894E40` · `#EEE0B9` · `#9C634F`

الشعار في `components/Logo.tsx`، ونسخة مستقلة في `public/logo.svg` (وهي الـ favicon في `app/icon.svg`).

## البنية

```
app/          صفحات App Router
components/   الهيدر، الفوتر، كروت المنتجات، السلة، اللوجو
lib/          بيانات المنتجات، السلة، إعداد Firebase
public/       الشعار وصور الأصناف
```

## التواصل

واتساب: <https://wa.me/201119346488>
