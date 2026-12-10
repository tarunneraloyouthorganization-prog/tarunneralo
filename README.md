# তারুণ্যের আলো যুব সংগঠন — ওয়েবসাইট

এটি সংগঠনের ওয়েবসাইটের প্রথম প্রকাশযোগ্য সংস্করণ। মোবাইল ও কম্পিউটার—দুই জায়গাতেই ব্যবহার উপযোগী।

## ফাইল
- `index.html` — ওয়েবসাইটের পেজ ও লেখা
- `styles.css` — ডিজাইন
- `app.js` — মোবাইল মেনু ও ছোট ইন্টারঅ্যাকশন
- `supabase_schema.sql` — ভবিষ্যৎ ডেটাবেসের প্রাথমিক কাঠামো

## GitHub-এ আপলোড করার নিয়ম
1. ZIP ফাইলটি Extract/Unzip করুন।
2. GitHub-এ `tarunneralo` repository খুলুন।
3. **Add file → Upload files** চাপুন।
4. Extract করা ফোল্ডারের ভেতরের সব ফাইল (`index.html`, `styles.css`, `app.js`, `README.md`, `supabase_schema.sql`) আপলোড করুন। ফোল্ডারের ভেতরে আরেকটি `tarunneralo_website` ফোল্ডার যেন তৈরি না হয়।
5. নিচে **Commit changes** চাপুন।
6. Repository-র **Settings → Pages** খুলুন।
7. **Deploy from a branch** নির্বাচন করুন; Branch `main`, Folder `/ (root)` দিয়ে Save করুন।
8. কিছুক্ষণ পর GitHub Pages-এ প্রকাশিত ঠিকানা দেখাবে।

## গুরুত্বপূর্ণ নিরাপত্তা নোট
এই সংস্করণটি প্রকাশযোগ্য ওয়েবসাইটের ফ্রন্টএন্ড। এতে এখনো বাস্তব Admin login, অনলাইন সদস্য নিবন্ধন জমা, ডেটাবেস, QR-ভিত্তিক সদস্য যাচাই চালু নেই। এগুলো চালুর আগে Supabase project, authentication, storage এবং Row Level Security নীতিমালা সেট করতে হবে। কোনো ব্যক্তিগত সদস্যতথ্য সরাসরি HTML/JavaScript-এ প্রকাশ করবেন না। QR যাচাই পাতায় কেবল অনুমোদিত সীমিত তথ্য দেখানো উচিত।

## সংগঠনের তথ্য
- নাম: তারুণ্যের আলো যুব সংগঠন
- English: Tarunner Alo Youth Organization
- নিবন্ধন: যুউঅ/ফরিদ-৬৪
- প্রতিষ্ঠা: ১৫ জানুয়ারি ২০২৬
- ঠিকানা: সদরপুর, ফরিদপুর
- ইমেইল: tarunneraloyouthorganization@gmail.com
- স্লোগান: সবাই মিলে করব কাজ, গড়ব মোরা মাদকমুক্ত সমাজ।
