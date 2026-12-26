# Personal AI Assistant — বিল্ড গাইড

## ফিচার যা এই কোডে আছে
- Claude API দিয়ে চ্যাট (MainActivity)
- "Open <app name>" বললে/লিখলে সেই অ্যাপ লঞ্চ (AppLauncher.kt)
- Wake word দিয়ে অ্যাক্টিভেট (AssistantForegroundService.kt) — ডিফল্ট "hey assistant", Settings থেকে বদলানো যায়
- WhatsApp auto-reply, toggle on/off (WhatsAppAccessibilityService.kt)
- Telegram/Messenger-এর জন্য টগল রাখা আছে (Settings UI-তে), কিন্তু সেগুলোর accessibility লজিক এখনো লেখা হয়নি —
  WhatsApp service-টা pattern হিসেবে কপি করে ওই অ্যাপের package name আর view-id বসালেই কাজ করবে।

## এপিকে বানানোর উপায়

### উপায় ১ (সবচেয়ে সহজ, কম্পিউটার লাগবে)
1. কম্পিউটারে Android Studio ইনস্টল করো (ফ্রি)
2. পুরো `PersonalAI` ফোল্ডারটা Android Studio দিয়ে "Open" করো
3. উপরে Gradle sync হতে দাও (ইন্টারনেট লাগবে, dependency ডাউনলোড হবে)
4. Build > Build Bundle(s)/APK(s) > Build APK(s)
5. `app/build/outputs/apk/debug/app-debug.apk` — এটাই তোমার APK, ফোনে ইনস্টল করো

### উপায় ২ (শুধু ফোন দিয়ে, একটু কঠিন)
- **AIDE** অ্যাপ (Android IDE, Play Store-এ আছে) দিয়ে এই প্রজেক্ট ফোল্ডার ওপেন করে বিল্ড করা যায়, তবে
  এই প্রজেক্টে ব্যবহৃত কিছু Gradle feature (viewBinding, নতুন AGP version) AIDE সাপোর্ট নাও করতে পারে —
  তখন ছোট ছোট adjustment লাগবে।
- **Termux + Gradle**: টেকনিক্যালি সম্ভব কিন্তু সেটআপ জটিল, নতুনদের জন্য সুপারিশ করি না।
- সবচেয়ে বাস্তব পথ: কোনো বন্ধুর ল্যাপটপ/ডেস্কটপে একবার Android Studio দিয়ে বিল্ড করে নেওয়া।

## জরুরি কথা — WhatsApp auto-reply নিয়ে
1. এই ফিচার **WhatsApp-এর অফিসিয়াল API না** — এটা Android-এর Accessibility Service ব্যবহার করে
   স্ক্রিনে কী আছে পড়ে এবং মানুষের মতো টাইপ করে পাঠায়। এটা তোমার **নিজের ফোনে, নিজের ব্যবহারের জন্য**
   স্বাভাবিক, কিন্তু WhatsApp-এর Terms of Service কঠোরভাবে পড়লে third-party automation নিষেধ করে —
   অর্থাৎ ঝুঁকি আছে (অ্যাকাউন্ট ব্যান হওয়ার সম্ভাবনা থাকলেও সাধারণত personal/light use-এ এটা rare)।
2. অ্যাপ ইনস্টলের পর তোমাকে **ম্যানুয়ালি** গিয়ে Settings > Accessibility > Personal AI on করতে হবে —
   এটা Android নিজেই বাধ্যতামূলক করে, কোনো অ্যাপ নিজে থেকে এটা on করতে পারে না (security এর জন্য)।
3. WhatsApp মাঝেমধ্যে তাদের অ্যাপের ভেতরের view-id বদলায়, তখন `MESSAGE_LIST_ID` / `ENTRY_BOX_ID` /
   `SEND_BUTTON_ID` এই কনস্ট্যান্টগুলো নতুন করে বের করে বসাতে হবে (Android Studio-র Layout Inspector
   দিয়ে বের করা যায়)।
4. Settings-এ WhatsApp toggle অফ রাখলে এই পুরো ফিচার সম্পূর্ণ নিষ্ক্রিয় থাকে — কোনো মেসেজ পড়া বা
   পাঠানো হয় না।

## Claude API Key
- console.anthropic.com থেকে একটা API key বানাও
- অ্যাপ খুলে Settings-এ গিয়ে key-টা বসাও
- এই key local ভাবে ফোনেই (SharedPreferences) থাকে, কোথাও পাঠানো হয় না আমাদের সার্ভারে

## পরের ধাপে যা যোগ করা যায়
- Telegram/Messenger-এর জন্য WhatsApp service-এর কপি বানিয়ে সেই অ্যাপের package+view-id বসানো
- "নির্দিষ্ট সময়ে মেসেজ পাঠাও" টাইপ scheduled message (WorkManager দিয়ে easy)
- ভালো wake-word detection এর জন্য Picovoice Porcupine SDK (ব্যাটারি কম খরচ করে, অফলাইনে কাজ করে)
