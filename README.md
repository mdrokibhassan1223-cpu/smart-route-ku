# Smart Route Khulna University

Interactive continuous campus map, shortest-path & alternative route finder, custom vehicle modes, and real-time GPS navigation app for **Khulna University (KU)** — ready for **GitHub Pages**, **PWABuilder**, and **Google Play Store (TWA)**.

## Folder Structure (Upload Ready)
```
smart-route-ku/
├── index.html              # Main self-contained PWA app
├── manifest.json           # Play Store / PWABuilder Web App Manifest
├── sw.js                   # Offline Service Worker
├── privacy-policy.html     # Privacy Policy (required by Google Play Console)
├── .nojekyll               # Prevents GitHub Pages Jekyll issues
├── icons/
│   ├── icon-192.png        # App icon (192x192)
│   ├── icon-512.png        # App icon (512x512)
│   └── icon-maskable-512.png # Adaptive Android maskable icon
└── screenshots/
    ├── screen-map.png      # Store / PWA screenshot 1
    └── screen-route.png    # Store / PWA screenshot 2
```

## Step 1: GitHub Pages-এ আপলোড ও লাইভ করা
1. `smart-route-ku-upload-ready.zip` ফাইলটি **Extract / Unzip** করুন।
2. আপনার GitHub Repository (`https://github.com/mdrokibhassan1223-cpu/smart-route-ku`) ওপেন করুন।
3. **Add file -> Upload files** (অথবা `uploading an existing file`) ক্লিক করুন।
4. `smart-route-ku` ফোল্ডারের **ভেতরের সব ফাইল ও ফোল্ডার** (`index.html`, `manifest.json`, `sw.js`, `privacy-policy.html`, `.nojekyll`, `icons/`, `screenshots/`) একসাথে Drag & Drop করুন (খেয়াল রাখবেন যেন `index.html` সরাসরি রিপোজিটরির রুটে থাকে)।
5. নিচে **Commit changes** বাটনে ক্লিক করুন।
6. এবার **Settings -> Pages -> Branch: `main` (`/ (root)`) -> Save** দিন।
7. ১-২ মিনিট পর আপনার লাইভ লিংক রেডি:
   - App URL: `https://mdrokibhassan1223-cpu.github.io/smart-route-ku/`
   - Privacy Policy URL: `https://mdrokibhassan1223-cpu.github.io/smart-route-ku/privacy-policy.html`

## Step 2: Google Play Store-এর জন্য Android App (`.aab` / `.apk`) বানানো
1. ব্রাউজারে **[https://www.pwabuilder.com](https://www.pwabuilder.com)** ওপেন করুন।
2. আপনার লাইভ লিংক `https://mdrokibhassan1223-cpu.github.io/smart-route-ku/` পেস্ট করে **Start** দিন।
3. **Package For Stores -> Android -> Generate Package** ক্লিক করুন।
   - Package ID: `com.ku.smartroute`
   - App Name: `Smart Route Khulna University`
   - Signing Key: `New` (ডাউনলোড করা Keystore ফাইলটি নিরাপদে রাখবেন!)
4. ডাউনলোড করা ZIP-এর ভেতরে দুটি জিনিস পাবেন:
   - `.aab` ফাইল -> এটি **Google Play Console**-এ আপলোড করবেন।
   - `assetlinks.json` -> আপনার GitHub রিপোজিটরিতে `.well-known/assetlinks.json` নামে আপলোড করলে অ্যাপ ওপেন করার সময় ব্রাউজারের অ্যাড্রেস বার আর দেখাবে না (১০০% নেটিভ অ্যাপের মতো দেখাবে)।
