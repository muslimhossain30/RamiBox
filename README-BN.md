# RamiBox Android starter

এই প্রজেক্টটি ফোনের browser দিয়ে GitHub-এ upload করে GitHub Actions-এ APK build করার জন্য।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
আপনার `MovieBox_Android_arm64.tar.gz` ফাইলে `moviebox-tui` নামে একটি Android ARM64 ELF terminal executable আছে। এটি Android graphical app/APK নয়। README অনুযায়ী এটি Termux ও external media player-এর জন্য তৈরি। তাই এই starter APK-তে RamiBox-এর UI এবং user-provided direct stream URL external player-এ খোলার সুবিধা আছে; MovieBox-এর internal provider/search/download engine এখনো যুক্ত নয়। সেটি যুক্ত করতে upstream Rust source/API integration এবং Android-compatible terminal/player bridge আলাদা করে port করতে হবে।

## ফোন থেকে APK build
1. GitHub-এ New repository তৈরি করুন: `RamiBox`
2. এই ZIP extract করে সব file/folder repository-র root-এ upload করুন (Add file → Upload files)।
3. Commit changes করুন।
4. Actions tab → `Build RamiBox APK` → Run workflow চাপুন (অথবা push হলেই build হবে)।
5. Build শেষ হলে workflow run খুলে Artifacts থেকে `RamiBox-debug-apk` download করুন।
6. ZIP extract করে `app-debug.apk` install করুন। Android চাইলে browser/file manager-কে Install unknown apps permission দিন।

এটি debug APK; Play Store release signing করা নয়।
