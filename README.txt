NID SMART SCANNER — STARTER VERSION

ফাইল:
- index.html : সম্পূর্ণ মোবাইল-ফ্রেন্ডলি ওয়েব অ্যাপ

চালানোর নিয়ম:
1. index.html Chrome/Firefox-এ খুলুন অথবা GitHub repository-তে upload করুন।
2. https://aistudio.google.com/apikey থেকে নিজের Gemini API Key নিন।
3. ওয়েবসাইটে Gemini API Key ঘরে বসিয়ে "সেশনে Key রাখুন" চাপুন।
4. NID-এর ছবি গ্যালারি বা ক্যামেরা দিয়ে দিন।
5. সম্মতি দিয়ে "NID স্ক্যান করুন" চাপুন।
6. পাওয়া তথ্য অবশ্যই আসল NID-এর সঙ্গে মিলিয়ে নিন।

নিরাপত্তা:
- এই starter version-এ ছবি বা ফলাফল কোনো নিজস্ব সার্ভারে সংরক্ষণ হয় না।
- API Key শুধু বর্তমান browser sessionStorage-এ থাকে।
- এটি client-side API call করে। নিজের API Key-সহ ওয়েবসাইট অন্যদের জন্য public করলে Key গোপন থাকবে না। Public multi-user deployment-এর আগে backend proxy, rate limit, authentication ও privacy policy যোগ করতে হবে।
- Google Gemini-তে ছবি পাঠানো হয়; সংবেদনশীল তথ্য পাঠানোর আগে ব্যবহারকারীর সম্মতি নিন।
- AI OCR ভুল করতে পারে; NID নম্বর, নাম, জন্মতারিখ যাচাই ছাড়া ব্যবহার করবেন না।

নোট:
এই starter-এ Gemini REST endpoint-এর model id gemini-3.8-flash ব্যবহার করা হয়েছে। Google AI Studio-তে আপনার key/project-এ মডেলটি উপলভ্য না থাকলে API error দেখাবে; তখন আপনার অ্যাকাউন্টে উপলভ্য vision-capable Gemini model ID বসাতে হবে।
