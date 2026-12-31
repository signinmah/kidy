# kidy.bd

| ফোল্ডার | কী | ঠিকানা |
|---|---|---|
| `kids/` | গেম, পাঠ, বই | kidy.bd |
| `parents/` | বন্ধন সার্কেল (এখন "শিগগিরই আসছে" পাতা) | parents.kidy.bd |
| `mockup/` | বন্ধনের মকআপ, শুধু নিজেদের দেখার জন্য | কোথাও ওঠে না |
| `tools/` | ঠিকানা বদলালে দরকারি পাতা | কোথাও ওঠে না |

## Cloudflare Pages: এক রিপো, দুটো প্রজেক্ট
| | প্রজেক্ট ১ | প্রজেক্ট ২ |
|---|---|---|
| Project name | `kidy` | `kidy-parents` |
| Production branch | `main` | `main` |
| Framework preset | None | None |
| Build command | খালি | খালি |
| Build output directory | `kids` | `parents` |
| Custom domain | `kidy.bd` | `parents.kidy.bd` |

## বদলানোর জায়গা
- বই: kidy.bd/add.html থেকে তালিকা কপি করে `kids/books.json`-এ বসান।
- পাঠ আর প্রশ্ন: `kids/lessons.js`
- বন্ধনের লিংক চালু: `kids/config.js`-এর `parents` ঘরে ঠিকানা লিখুন।

## এখানে কখনো রাখবেন না
ভর্তির লিস্ট, কারো নাম বা ফোন নম্বর, পাসওয়ার্ড, API key, বইয়ের PDF। `mockup/` কখনো কোনো ডোমেইনে তুলবেন না, মানুষ আসল ভেবে নম্বর লিখে ফেলতে পারে।
