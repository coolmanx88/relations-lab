# مختبر العلاقات | Relations Lab

ألغاز رياضية بصرية عربية/إنجليزية تُحل برؤية العلاقة: تجميع، إلغاء، استبدال، ونقطة مفتاح.
Bilingual Arabic/English visual math puzzles solved by seeing the relation: grouping, cancelling, substitution and the key point.

## المحتوى | Contents

- `index.html` — الموقع كاملًا في ملف واحد (HTML/CSS/JS)، بلا خطوة بناء وبلا مكتبات خارجية عدا خط Google Fonts مع بديل نظامي.
  The whole site in one file (HTML/CSS/JS), no build step and no external libraries except Google Fonts with a system fallback.
- `.nojekyll` — يمنع معالجة Jekyll على GitHub Pages. Prevents Jekyll processing on GitHub Pages.

ثمانية أنواع ألغاز بمولّدات لا نهائية وحل وحيد مضمون، تلميحات من ثلاث درجات، شرح مرسوم خطوة خطوة، لغز يومي، ونجوم وتقدم محفوظة على جهاز اللاعب.
Eight puzzle types with endless generators and guaranteed unique solutions, three-level hints, step-by-step drawn explanations, a daily puzzle, and stars/progress saved on the player's device.

## النشر على GitHub Pages | Publishing on GitHub Pages

1. أنشئ مستودعًا جديدًا على GitHub وارفع ملفات هذا المجلد (`index.html` و`README.md` و`.nojekyll`) إلى الفرع `main`.
   Create a new GitHub repository and push this folder's files (`index.html`, `README.md`, `.nojekyll`) to the `main` branch.
2. في المستودع: **Settings ← Pages**، واختر المصدر **Deploy from a branch**، الفرع `main` والمجلد `/ (root)`، ثم احفظ.
   In the repository: **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. بعد دقيقة تقريبًا يصبح الموقع على `https://<username>.github.io/<repo>/`.
   After about a minute the site is live at `https://<username>.github.io/<repo>/`.

لا يحتاج الموقع خادمًا أو قاعدة بيانات؛ التقدم يُحفظ في متصفح اللاعب (`localStorage`).
No server or database is needed; progress is stored in the player's browser (`localStorage`).
