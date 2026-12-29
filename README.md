# ملیسا کالکشن | Melissa Collection

فروشگاه آنلاین تخصصی **لباس زیر زنانه** با الهام از دیجی‌کالا

**اینستاگرام:** [melissa.collectiion](https://www.instagram.com/melissa.collectiion/)

---

## ویژگی‌های اصلی

- طراحی شبیه دیجی‌کالا (دسته‌بندی، جستجو، فیلتر، سبد خرید)
- فقط محصولات لباس زیر زنانه (سوتین، شورت، نیم‌تنه، ست ورزشی، لباس خواب و ...)
- پنل مدیریت برای افزودن/ویرایش محصولات
- **حذف خودکار پس‌زمینه عکس** و تبدیل به پس‌زمینه سفید (با API مثل Photoroom)
- زوم و بزرگنمایی روی عکس محصول با ضربه/کلیک
- دسته‌بندی کامل + فیلتر (سایز، رنگ، قیمت، برند)
- SEO قوی (Next.js SSR/SSG + Schema.org + متا تگ‌های کامل)
- امنیت بالا (احراز هویت، اعتبارسنجی سمت سرور، CSRF، rate limiting، headers امنیتی)
- واکنش‌گرا (موبایل‌اول)

---

## تکنولوژی پیشنهادی (Stack)

| لایه | تکنولوژی |
|------|----------|
| Frontend | Next.js 15 (App Router) + TypeScript + Tailwind CSS + shadcn/ui |
| Backend / CMS | Payload CMS یا Medusa.js یا Prisma + PostgreSQL |
| تصاویر | Cloudinary یا Vercel Blob + Photoroom API برای حذف پس‌زمینه |
| احراز هویت | NextAuth.js یا Clerk |
| پرداخت | زرین‌پال / پی‌پینگ / اسنپ‌پی (برای ایران) |
| هاست | Vercel + دیتابیس Neon/Supabase |
| SEO | next-seo + JSON-LD Product schema |

---

## ساختار پیشنهادی پوشه‌ها

```
melissa-collection/
├── app/
│   ├── (store)/          # صفحات فروشگاه
│   │   ├── page.tsx      # صفحه اصلی
│   │   ├── category/[slug]/
│   │   ├── product/[slug]/
│   │   ├── search/
│   │   ├── cart/
│   │   └── checkout/
│   ├── (admin)/          # پنل مدیریت
│   │   └── dashboard/
│   ├── api/
│   │   ├── products/
│   │   ├── upload/       # آپلود + حذف پس‌زمینه
│   │   └── auth/
│   └── layout.tsx
├── components/
│   ├── product/
│   │   ├── ProductCard.tsx
│   │   ├── ProductGallery.tsx  # با قابلیت زوم
│   │   └── ImageZoom.tsx
│   ├── category/
│   ├── cart/
│   └── ui/               # shadcn components
├── lib/
│   ├── db.ts
│   ├── photoroom.ts      # حذف پس‌زمینه
│   └── seo.ts
├── types/
└── public/
```

---

## قابلیت حذف پس‌زمینه خودکار

در پنل ادمین وقتی عکس آپلود می‌شود:

1. فایل به API (Photoroom یا remove.bg جایگزین) فرستاده می‌شود
2. پس‌زمینه حذف و با رنگ سفید (#FFFFFF) جایگزین می‌شود
3. عکس نهایی در Cloudinary/Vercel Blob ذخیره می‌شود

کد نمونه (Node.js):

```ts
// lib/photoroom.ts
export async function removeBackgroundToWhite(file: File) {
  const formData = new FormData();
  formData.append('image_file', file);
  formData.append('bg_color', 'FFFFFF');

  const res = await fetch('https://sdk.photoroom.com/v1/segment', {
    method: 'POST',
    headers: { 'x-api-key': process.env.PHOTOROOM_API_KEY! },
    body: formData,
  });

  if (!res.ok) throw new Error('Background removal failed');
  return res.blob(); // PNG با پس‌زمینه سفید
}
```

---

## زوم تصویر

از کتابخانه‌هایی مثل `react-medium-image-zoom` یا پیاده‌سازی سفارشی با `transform: scale` و touch events استفاده کنید تا با ضربه روی عکس، بزرگنمایی فعال شود.

---

## دسته‌بندی‌های پیشنهادی (از روی اینستاگرام)

- نیم‌تنه (Nimtene)
- ست ورزشی
- سوتین
- شورت / بیکینی
- لباس خواب / بادی
- لباس زیر اورجینال
- مایو

---

## امنیت

- تمام APIها با اعتبارسنجی Zod
- Rate limiting
- HTTP Security Headers (CSP, HSTS, X-Frame-Options, ...)
- احراز هویت ادمین قوی
- هیچ کلید API در کلاینت نباشد
- آپلود فایل فقط با نوع و اندازه مجاز

---

## مراحل بعدی برای راه‌اندازی

1. کلون کردن این مخزن
2. نصب Next.js + Tailwind + shadcn/ui
3. راه‌اندازی دیتابیس (Neon یا Supabase)
4. اتصال Photoroom API Key
5. ساخت پنل ادمین ساده برای افزودن محصول
6. اتصال درگاه پرداخت ایرانی
7. دیپلوی روی Vercel

---

## لینک‌های مفید

- اینستاگرام فروشگاه: https://www.instagram.com/melissa.collectiion/
- آدرس فیزیکی (از بیو): بابل، مجتمع تجاری شهریار، طبقه دوم، واحد ۳۲
- تلفن: ۰۹۳۵۳۴۲۰۴۵۸

---

ساخته‌شده برای **ملیسا کالکشن** 💎
