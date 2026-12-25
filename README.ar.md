<p align="center"><img src="docs/logo.png" width="120" alt="شعار ستوديو ريكسار"></p>
<h1 align="center">ستوديو ريكسار</h1>
<p align="center"><b>أوسمة وبنرات متحركة</b><br><a href="README.md">English</a> · <a href="https://rexar.net">rexar.net</a> · <a href="https://forum.rexar.net">المنتدى</a></p>

<p align="center">
<img src="docs/examples/badge-gold.gif" alt="وسام ذهبي">
<img src="docs/examples/badge-verified.gif" alt="وسام موثّق">
<img src="docs/examples/badge-seal.gif" alt="ختم جديد">
<img src="docs/examples/badge-neon.gif" alt="إطار نيون">
<img src="docs/examples/badge-lights.gif" alt="إطار مصابيح">
<img src="docs/examples/badge-fire.gif" alt="إطار نار">
</p>
<p align="center"><img src="docs/examples/banner-sale.gif" alt="بنر تخفيضات"></p>

<div dir="rtl">

برنامج لويندوز يصنع الأوسمة المتحركة والبنرات الإعلانية والمنشورات. اختر المقاس، وابدأ من تصميم جاهز، واكتب نصك، وحدد حركته، ثم صدّره. كل الصور التي في الأعلى من صنع البرنامج، وكل وسام منها أقل من 50 كيلوبايت.

## التحميل

### التثبيت بأمر واحد (الأسهل)

افتح PowerShell من قائمة ابدأ، والصق هذا الأمر ثم اضغط Enter. يحمّل البرنامج من هذه الصفحة، ويتأكد أن الملف مطابق للأصل، ثم يفتحه.

</div>

```powershell
$ProgressPreference='SilentlyContinue'; $f="$env:TEMP\Rexar-Studio-Setup.exe"; iwr https://github.com/rexarsystems/RexarStudio/releases/download/v1.0.0/Rexar-Studio-Setup.exe -OutFile $f -UseBasicParsing; if ((Get-FileHash $f).Hash -eq 'c5fd2fb1db402c1101557e4af1bd300d2fbb5996d36686ecbafec342623895f5') { & $f } else { 'File does not match, do not open it' }
```

<div dir="rtl">

### أو حمّله من المتصفح

**[حمّل ستوديو ريكسار لويندوز](https://github.com/rexarsystems/RexarStudio/releases/latest/download/Rexar-Studio-Setup.exe)** · [الجديد في كل إصدار](../../releases)

قد يعرض ويندوز رسالة «ناشر غير معروف»، لأن البرنامج جديد ولا يحمل شهادة ناشر من ويندوز بعد.

## المميزات

- **مقاسات جاهزة:** أوسمة ورتب المنتديات، والبنرات الإعلانية المعروفة، والستوري والمنشورات، أو أي مقاس تريده.
- **عربية صحيحة وإنجليزية:** الحروف متصلة كما يجب، والواجهة كلها تنعكس مع اللغة.
- **الحركة:** دخول وخروج وحركة مستمرة لكل عنصر، على خط زمني بسيط.
- **12 إطارًا، منها 8 متحركة:** لمعة ونار وكهرباء ونيون وقوس قزح ومصابيح ونجوم وخطوط.
- **أقصى حجم للملف:** اكتب حد منتداك أو شبكة الإعلانات، والبرنامج يخفف الألوان والحركة قدر الحاجة فقط.
- **التصدير:** GIF و WebP و APNG، أو صورة ثابتة PNG.
- **الخصوصية:** لا حساب ولا رفع لتصاميمك. يتصل البرنامج فقط لفحص التحديثات، ويمكنك إيقاف ذلك.

## صور من البرنامج

![الصفحة الرئيسية](docs/screenshots/home-ar.png)

![المحرر](docs/screenshots/editor-ar.png)

![نافذة التصدير وأقصى حجم للملف](docs/screenshots/export-ar.png)

## تحميل آمن

- حمّل من هذه الصفحة أو من روابط [rexar.net](https://rexar.net) فقط.
- التحديثات موقّعة رقميًا. يرفض البرنامج أي تحديث لم توقّعه أنظمة ريكسار، وينبهك إذا عُدّل ملفه.
- مع كل إصدار ملف `SHA256.txt`. للتأكد من ملفك في PowerShell:

</div>

```powershell
Get-FileHash .\Rexar-Studio-Setup.exe
```

<div dir="rtl">

## ملفات المشاريع (`.rex`)

يحفظ ستوديو ريكسار المشاريع القابلة للتعديل في ملفات `.rex`. تجد شرح محتواها في [صفحة توثيق الصيغة](docs/rex-format.md#بالعربية).

## الأسئلة والاقتراحات

حياكم في [منتديات ريكسار](https://forum.rexar.net).

---

© 2026 أنظمة ريكسار. جميع الحقوق محفوظة. هذا المستودع للتحميل والتعريف فقط، والبرنامج ليس مفتوح المصدر.

</div>
