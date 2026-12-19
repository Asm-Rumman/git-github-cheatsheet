# Git ও GitHub চিটশিট (বাংলা)

ইংরেজি সংস্করণ: [CHEATSHEET.md](CHEATSHEET.md)

## প্রথমবারের সেটআপ
~~~
git config --global user.name "আপনার নাম"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
~~~

## নতুন প্রজেক্ট শুরু
~~~
git init                         # বর্তমান ফোল্ডারকে রিপোজিটরি বানান
git clone https://github.com/USER/REPO.git   # আগে থেকে থাকা রিপোজিটরির কপি নিন
~~~

## প্রতিদিনের কাজ
~~~
git status                       # কী কী বদলেছে দেখুন
git add file.txt                 # একটি ফাইল স্টেজ করুন (সব ফাইলের জন্য: git add .)
git commit -m "লগইন পেজ যোগ"     # বার্তাসহ একটি স্ন্যাপশট সংরক্ষণ করুন
git log --oneline                # সংক্ষিপ্ত ইতিহাস
git diff                         # স্টেজ না করা পরিবর্তন; স্টেজ করাগুলোর জন্য --staged
~~~

## ব্রাঞ্চ
~~~
git branch                       # সব ব্রাঞ্চের তালিকা
git switch -c feature/login      # নতুন ব্রাঞ্চ বানিয়ে সেখানে যান
git switch main                  # main-এ ফিরে যান
git merge feature/login          # ব্রাঞ্চটি বর্তমান ব্রাঞ্চে মার্জ করুন
git branch -d feature/login      # মার্জ হয়ে যাওয়া ব্রাঞ্চ মুছুন
~~~

## GitHub-এর সাথে কাজ
~~~
git remote add origin https://github.com/USER/REPO.git
git push -u origin main          # প্রথমবার পুশ; পরে শুধু: git push
git pull                         # সর্বশেষ পরিবর্তন এনে মার্জ করুন
git fetch                        # মার্জ না করে শুধু নামিয়ে আনুন
~~~

## ভুল ঠিক করা
~~~
git restore file.txt             # ফাইলের স্টেজ না করা পরিবর্তন বাতিল
git restore --staged file.txt    # স্টেজ থেকে সরান, পরিবর্তন থাকবে
git commit --amend -m "ভালো বার্তা"   # সর্বশেষ কমিট ঠিক করুন (পুশের আগে)
git revert COMMIT_ID             # পুরোনো কমিটের উল্টো একটি নতুন কমিট (শেয়ার্ড ব্রাঞ্চে নিরাপদ)
git stash / git stash pop        # কাজ সাময়িক সরিয়ে রাখুন, পরে ফিরিয়ে আনুন
~~~

## ভালো অভ্যাস
- ছোট ও সম্পর্কিত পরিবর্তনে স্পষ্ট বার্তাসহ কমিট করুন ("তারিখের ফরম্যাট ঠিক করা", "update" নয়)।
- পুশের আগে পুল করুন এবং প্রতিটি ফিচারের জন্য আলাদা ব্রাঞ্চে কাজ করুন।
- <code>.gitignore</code> ব্যবহার করুন, যাতে পাসওয়ার্ড, <code>.env</code> ফাইল, ভার্চুয়াল এনভায়রনমেন্ট ও বিল্ড ফাইল কমিট না হয়।
- পাসওয়ার্ড, API কী বা টোকেন কখনো কমিট করবেন না। ভুল করে করে ফেললে সেগুলো বদলে ফেলুন; শুধু ফাইল মুছে ফেললেই যথেষ্ট নয়।

## GitHub Pages দিয়ে সাইট প্রকাশ
1. <code>index.html</code> সহ প্রজেক্টটি একটি রিপোজিটরিতে পুশ করুন।
2. রিপোজিটরির **Settings > Pages**-এ গিয়ে **Deploy from a branch** বেছে নিন, <code>main</code> ও <code>/ (root)</code> সিলেক্ট করে Save দিন।
3. এক মিনিট পর সাইটটি <code>https://USER.github.io/REPO/</code> ঠিকানায় চালু হবে।
