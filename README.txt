Connectable কার্ড মেকার (ফোনে ইনস্টল করার অ্যাপ)

ফোনে ইনস্টল করতে এই ফোল্ডারের সব ফাইল একটা ফ্রি ওয়েবসাইটে (HTTPS) তুলতে হবে।
সবচেয়ে সহজ উপায়: GitHub Pages
 1. github.com-এ নতুন Public repository খুলুন (নাম যেমন: card-maker)।
 2. Add file -> Upload files দিয়ে এই ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার (index.html, sw.js, manifest.webmanifest, jszip.min.js, fonts, icons) তুলুন, Commit করুন।
 3. Settings -> Pages -> Source: "Deploy from a branch", Branch: main, Folder: / (root), Save।
 4. ১-২ মিনিট পর লিংক পাবেন: https://আপনার-ইউজারনেম.github.io/card-maker/

ফোনে আইকন বসাতে:
 Android (Chrome): লিংক খুলুন, ডান-উপরের তিন ডট মেনু -> "Install app" বা "Add to Home screen"।
 iPhone (Safari): লিংক খুলুন, Share বাটন -> "Add to Home Screen"।

অ্যাপ আপডেট করতে হলে ফাইল বদলে আবার আপলোড করুন। sw.js-এর CACHE নামের শেষের সংখ্যা (v1) বাড়িয়ে দিলে ভালো।
