# Common Attacks — Notes

Yeh short notes meri apni learning ke liye hain. Har attack ko samajhna aur us se bachna seekhna maqsad hai.

## Phishing

### What it is
Phishing mein attacker fake email, SMS ya website bana kar user ko dhoka deta hai taake wo apna password, OTP ya personal information de de. Aksar yeh kisi trusted brand ya bank ki copy lagti hai.

### How to recognize
- Sender ka email address ajeeb ya ghalat spelling wala ho
- Message mein jaldi / urgency ho, jaise "account band ho jaye ga, abhi click karo"
- Link par hover karne se asal URL kuch aur dikhe
- Grammar / spelling mistakes, ya ajeeb si language
- OTP, password ya card details maangi jayen — koi asli bank yeh email se nahi maangta

### How to protect
- Link par click karne se pehle URL achi tarah check karo
- Website ko khud type kar ke kholo, email ke link se nahi
- Two-factor authentication (2FA) on rakho
- Har account ke liye alag, strong password use karo
- Shak ho to message ko ignore / report karo

## SQL Injection

### What it is
SQL Injection mein attacker website ke input field (jaise login ya search box) mein SQL code likh deta hai. Agar website input ko sahi check na kare, to database attacker ki marzi ki query chala sakta hai aur data leak ho sakta hai.

### How to recognize
- Website ke errors mein database / SQL ki details dikhna
- Input mein ajeeb characters par ajeeb result aana (sirf apne lab mein test karna hai)
- Login bina sahi password ke ho jana (yeh sirf apne practice lab mein check karna hai)

### How to protect
- Prepared statements / parameterized queries use karo
- User input ko hamesha validate aur sanitize karo
- Database user ko sirf utni permission do jitni zaroorat hai (least privilege)
- Error messages mein database ki andar ki details na dikhao
- Apni website / app ko regularly update rakho

> Note: Yeh notes sirf learning ke liye hain. Kisi bhi technique ko sirf apne lab machines par practice karna hai, kisi doosri website par nahi.
