HRIDOY TV Android TV অ্যাপ — স্থানীয় Termux সার্ভার সংস্করণ

এই Android TV অ্যাপটি আপনার ফোনের Termux/Nginx-এ চালানো HRIDOY TV Panel খুলবে।
বর্তমান ঠিকানা: http://192.168.1.101:8080/

গুরুত্বপূর্ণ:
1. Android TV এবং ফোন একই Wi-Fi নেটওয়ার্কে থাকতে হবে।
2. ফোনে Termux খুলে Nginx চালু রাখুন।
3. ফোনের Wi-Fi IP বদলে গেলে MainActivity.java-তে HOME_URL পরিবর্তন করে আবার APK build করতে হবে।
4. এটি WebView wrapper; এটি নিজে কোনো TV channel বা stream সরবরাহ করে না।
5. কেবল আপনার মালিকানাধীন বা ব্যবহারের অনুমতি থাকা স্ট্রিম ব্যবহার করুন।

APK build করার নিয়ম:
1. ZIP extract করুন।
2. Android Studio-তে extracted HridoyTV_AndroidTV folder Open করুন।
3. Gradle Sync সম্পন্ন হতে দিন (ইন্টারনেট লাগবে)।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
5. APK পাওয়া যাবে: app/build/outputs/apk/debug/app-debug.apk

প্রয়োজন: Android Studio, JDK 17, Android SDK Platform 35 এবং ইন্টারনেট।
দ্রষ্টব্য: এই ZIP হলো Android Studio project, তৈরি APK নয়। এই পরিবেশে Android SDK/Gradle build tool না থাকায় APK compile করা সম্ভব হয়নি। Windows 7 এবং 2 GB RAM-এ বর্তমান Android Studio/SDK build চালানো বাস্তবসম্মত নয়; Android Studio সমর্থিত নতুন কম্পিউটার ব্যবহার করুন।
