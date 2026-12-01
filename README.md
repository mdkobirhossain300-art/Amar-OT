# Amar OT — আমার OT খাতা

বাংলা PWA: দৈনিক হাজিরা, OT, মাসভিত্তিক বেতন/বোনাস, ইতিহাস, PIN gate ও ব্যাকআপ।

## GitHub-এ বসানোর নিয়ম
এই ZIP-এর ফাইলগুলো Repository-এর root-এ আপলোড করে পুরোনো একই নামের ফাইল replace করুন:
- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png
- kobir-photo.jpg

তারপর GitHub → Settings → Pages → Deploy from a branch → main → /(root) → Save.
কিছুক্ষণ পর Pages URL খুলে Chrome menu → Install app / Add to Home screen.

## ডেটা ও গোপনীয়তা
এই সংস্করণে প্রতিটি ব্রাউজারের localStorage-এ ডেটা থাকে; আলাদা ডিভাইস/ব্রাউজারে আলাদা হিসাব। PIN স্ক্রিনটি সাধারণ লক, এনক্রিপশন বা সার্ভার-ভিত্তিক বহু-ব্যবহারকারী authentication নয়। একই ডিভাইসের browser storage-এ প্রবেশাধিকার থাকলে ডেটা পড়া সম্ভব। PIN ভুলে গেলে ডেটা রিকভারি হয় না; নিয়মিত JSON backup ডাউনলোড করুন। সত্যিকারের বহু-ব্যবহারকারী লগইন, encrypted cloud sync, account recovery-এর জন্য backend দরকার।
