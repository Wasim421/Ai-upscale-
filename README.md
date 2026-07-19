# AI Video Upscaler (Cloud, Free)

একটা ছোট Android app — ভিতরে একটা WebView, যেটা ফ্রি Hugging Face Space (`Nick088/Real-ESRGAN_Pytorch`) ব্যবহার করে ভিডিও upscale করে। ভিডিও প্রসেসিং তোমার ফোনে হয় না, ক্লাউডে হয় (তাই ইন্টারনেট লাগবে)।

## কীভাবে কাজ করে

1. অ্যাপে ভিডিও সিলেক্ট করো
2. Upscale লেভেল বেছে নাও (x2 / x4 / x8)
3. "Upscale শুরু করো" চাপো — ভিডিও ক্লাউডে যায়, প্রসেস হয়ে ফেরত আসে
4. প্রিভিউ দেখে ডাউনলোড করো

## Termux দিয়ে push করা

```bash
pkg update && pkg install git -y
git config --global user.name "তোমার নাম"
git config --global user.email "তোমার ইমেইল"
```

GitHub এ নতুন empty repo বানাও, তারপর:

```bash
cd upscale-app
git config --global --add safe.directory "$(pwd)"
git init
git add .
git commit -m "AI video upscaler app"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git push -u origin main
```

## APK কোথায় পাবে

এটা GitHub **Pages** না — তাই কোনো ওয়েবসাইট লিংক আসবে না। Push করার পর:

1. রিপোর **Actions** ট্যাবে গিয়ে `Build APK` ওয়ার্কফ্লো শেষ হওয়া পর্যন্ত অপেক্ষা করো (২-৫ মিনিট)
2. রিপোর মেইন পেজে ডান দিকে **Releases** সেকশনে যাও (অথবা সরাসরি `https://github.com/USERNAME/REPO_NAME/releases/tag/latest`)
3. সেখানে **ai-upscaler.apk** ফাইলটা থাকবে — এটাই সরাসরি ডাউনলোড করে ইন্সটল করবে

প্রতিবার নতুন push দিলে এই একই Release-এ নতুন APK আপডেট হয়ে যাবে (tag: `latest`)।

## ইন্সটল করতে

- APK ফাইলটা ফোনে ডাউনলোড করো
- Chrome/Files app থেকে খুললে "Install unknown app" পারমিশন চাইবে — সেটা অন করে দাও
- এটা debug build, তাই সরাসরি ইন্সটল হয়ে যাবে, কোনো সাইনিং কী লাগবে না

## জরুরি নোট

- এটা একটা **ফ্রি কমিউনিটি সার্ভিস** ব্যবহার করে — মাঝে মাঝে busy/sleep অবস্থায় থাকতে পারে, তখন আবার চেষ্টা করতে হবে
- বড় ভিডিওতে (বিশেষ করে x8) অনেক সময় লাগবে, ধৈর্য ধরতে হবে
- যদি "আউটপুট ভিডিও লিংক পাওয়া যায়নি" এরর আসে, তার মানে Hugging Face Space টা তাদের কোড আপডেট করেছে — তখন `app/src/main/assets/index.html` ফাইলে `API_NAME` ভ্যারিয়েবলটা Space এর "Use via API" পেজ দেখে ঠিক করে আবার push দিতে হবে
- চাইলে `index.html` এর `SPACE_ID` বদলে অন্য কোনো Real-ESRGAN video Space ব্যবহার করা যায়

## পরে আপডেট করার সময়

```bash
cd upscale-app
git add .
git commit -m "update"
git push
```
