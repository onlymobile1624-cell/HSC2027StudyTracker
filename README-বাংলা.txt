HSC 2027 Study Tracker — Android Studio Project

এটি একটি native Android অ্যাপের সোর্স প্রজেক্ট। Kotlin ও Jetpack Compose ব্যবহার করা হয়েছে।

চালানোর নিয়ম:
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. ZIP ফাইলটি Extract করুন।
3. Android Studio > Open দিয়ে HSC2027StudyTracker ফোল্ডারটি খুলুন।
4. Gradle Sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন।
5. USB debugging চালু করা Android ফোন যুক্ত করুন অথবা Emulator চালু করুন।
6. Run ▶ চাপুন।

APK তৈরি:
1. Android Studio মেনু থেকে Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
2. Build শেষ হলে 'locate' চাপলে APK ফাইল পাবেন।
3. APK ফোনে নিয়ে ইনস্টল করুন। ফোনে প্রয়োজন হলে Install unknown apps অনুমতি দিন।

গুরুত্বপূর্ণ:
- এই ZIP-এ Android Studio project source আছে, তৈরি করা APK নয়।
- APK কম্পাইল করতে Android Studio ও Android SDK-সহ কম্পিউটার প্রয়োজন।
- অ্যাপে প্রথমে অধ্যায়গুলো ফাঁকা থাকবে। নিজের বই/কলেজের নির্দিষ্ট সিলেবাস দেখে অধ্যায়ের নাম যোগ করুন।
- অগ্রগতি ফোনের SharedPreferences-এ সেভ হয়।
- অ্যাপের ডেটা Clear করলে সংরক্ষিত অধ্যায় ও অগ্রগতি মুছে যাবে।

অনলাইনে APK Build (কম্পিউটার ছাড়াই চেষ্টা করতে পারেন):
1. ZIP Extract করুন।
2. GitHub-এ নতুন Public বা Private repository তৈরি করুন।
3. Extract করা প্রজেক্টের সব ফাইল ও .github ফোল্ডার repository-তে upload/commit করুন।
4. GitHub repository-এর Actions tab খুলুন।
5. "Build Android APK" workflow নির্বাচন করে "Run workflow" চাপুন।
6. Build সফল হলে workflow run-এর নিচে Artifacts থেকে HSC2027StudyTracker-debug-apk ডাউনলোড করুন।
7. ZIP artifact extract করে app-debug.apk ফোনে ইনস্টল করুন।

নোট: GitHub account এবং repository দরকার। এটি unsigned debug APK; নিজের ফোনে ইনস্টল করার জন্য উপযুক্ত, Play Store প্রকাশের জন্য signed release build নয়।
