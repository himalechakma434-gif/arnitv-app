ARNI TV - Android অ্যাপের প্রজেক্ট
====================================

এই অ্যাপ আপনার সাইট (strings.xml-এর site_url) অ্যাপের ভেতরে খোলে।
ফুলস্ক্রিন ভিডিও, ব্যাক বোতাম, ইন্টারনেট না থাকলে "আবার চেষ্টা করুন" পেজ আছে।

সাইটের ঠিকানা বদলাতে:
  app/src/main/res/values/strings.xml  ফাইলে site_url বদলান।

APK বানানোর দুটো উপায়
------------------------

উপায় ১: GitHub দিয়ে (Android Studio ছাড়াই, বিনামূল্যে)
  1. github.com-এ বিনামূল্যে অ্যাকাউন্ট খুলুন, New repository বানান (নাম: arnitv-app)।
  2. এই প্রজেক্টের সব ফাইল ও ফোল্ডার repository-তে আপলোড করুন।
     (কম্পিউটারে Add file > Upload files; ফোল্ডারসহ টেনে ছেড়ে দিন।)
  3. .github/workflows/build.yml ফাইলটা আপলোডে বাদ গেলে (লুকানো ফোল্ডার):
       Add file > Create new file > নামের ঘরে লিখুন:  .github/workflows/build.yml
       ফাইলের লেখা পেস্ট করে Commit করুন।
  4. Actions ট্যাব > "Build APK" > Run workflow চাপুন।
  5. ৫-১০ মিনিট পর সবুজ টিক এলে ওই run খুলুন, নিচে Artifacts-এ
     "ARNI-TV-apk" নামিয়ে জিপ খুলুন। ভেতরে app-debug.apk।

উপায় ২: Android Studio দিয়ে (কম্পিউটারে)
  1. Android Studio (বিনামূল্যে) ইনস্টল করুন।
  2. File > Open > এই ফোল্ডারটা বেছে নিন। Gradle সিঙ্ক শেষ হতে দিন।
  3. Build > Build Bundle(s) / APK(s) > Build APK(s)।
  4. app/build/outputs/apk/debug/app-debug.apk ফাইল পাবেন।

ফোনে ইনস্টল
  APK ফোনে নামিয়ে খুলুন। "অজানা উৎস থেকে ইনস্টল"-এর অনুমতি চাইলে শুধু এই ফাইলের জন্য দিন।

জানা দরকার
  - এটা debug চাবিতে স্বাক্ষর করা APK। নিজের ফোনে ও বন্ধুদের দিতে ঠিক আছে।
    Google Play-তে দিতে চাইলে আলাদা release চাবি (keystore) লাগবে।
  - নিজের লোগো বদলাতে app/src/main/res এর mipmap-* ও drawable-nodpi ফোল্ডারের ছবি বদলান।
