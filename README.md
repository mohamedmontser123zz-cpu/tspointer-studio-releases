<div dir="rtl" lang="ar">

# TSPointer Studio

برنامج الكمبيوتر الخاص بمؤشر العروض **TSPointer** من TechnoSpace.

اضغط زر المؤشر، والشاشة تتفاعل مع المكان الذي تشير إليه: كشاف ضوء، عدسة مكبّرة، نقطة ليزر، قلم للرسم على الشاشة، شريط قراءة، أو ستارة تعتّم الشاشة. ومعه ساعة للعرض تعدّ الشرائح، ومستوى بطارية المؤشر، وإعدادات المؤشر نفسه.

## التحميل (ويندوز 10 و 11)

### [⬇ تحميل TSPointerStudio-Setup.exe](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio-Setup.exe)

1. افتح الملف بعد التحميل. يتم التثبيت تلقائياً ويفتح البرنامج.
2. إذا ظهرت نافذة زرقاء «Windows protected your PC»، اضغط **More info** ثم **Run anyway**.
3. أول مرة فقط: من إعدادات البلوتوث في ويندوز، اختر **TSPointer** لربط المؤشر (بدون رقم سري).

البرنامج يحدّث نفسه تلقائياً عند صدور نسخة جديدة.

## التحميل (لينكس)

### [⬇ تحميل TSPointerStudio.deb](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio.deb) — أوبنتو وديبيان

1. افتح الطرفية (Terminal) في مجلد التحميل، وثبّت البرنامج:

<div dir="ltr">

```bash
sudo apt install ./TSPointerStudio.deb
```

</div>

2. مرة واحدة فقط: اسمح للبرنامج بالاتصال بالمؤشر، ثم أطفئ المؤشر وشغّله:

<div dir="ltr">

```bash
echo 'KERNEL=="hidraw*", KERNELS=="0005:E502:A111.*", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/70-tspointer.rules
sudo udevadm control --reload && sudo udevadm trigger
```

</div>

3. افتح **TSPointer Studio** مرة واحدة من قائمة البرامج. بعدها يبدأ مع الكمبيوتر ويبقى في الخلفية بجانب الساعة.

للتوزيعات الأخرى (فيدورا، آرتش…): [⬇ TSPointerStudio.AppImage](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio.AppImage). اجعله قابلاً للتشغيل ثم افتحه، والخطوة 2 كما هي.

برنامج لينكس لا يحدّث نفسه: لتثبيت نسخة جديدة، حمّلها وثبّتها بنفس الطريقة.

## التحميل (ماك)

### [⬇ تحميل TSPointerStudio.dmg](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio.dmg)

ملف واحد لأجهزة ماك بمعالجات Apple ومعالجات Intel.

1. افتح الملف واسحب **TSPointer Studio** إلى مجلد **Applications**.
2. أول مرة يرفض النظام فتح البرنامج: افتح **System Settings ← Privacy & Security**، انزل إلى أسفل الصفحة واضغط **Open Anyway**.
3. أول مرة فقط: من إعدادات البلوتوث، اختر **TSPointer** لربط المؤشر.

العدسة المكبّرة تطلب مرة واحدة الإذن بتسجيل الشاشة. برنامج ماك لا يحدّث نفسه: لتثبيت نسخة جديدة، حمّلها وثبّتها بنفس الطريقة.

نسخة ماك جديدة: جُرّبت على أجهزة GitHub، ولم تُجرَّب بعد مع مؤشر حقيقي.

</div>

---

# TSPointer Studio

The desktop app for the **TSPointer** presentation pointer by TechnoSpace.

Hold the pointer button and the screen reacts where you point: a spotlight, a magnifier, a laser dot, ink, a reading band or a curtain. It also runs a presentation clock that counts your slides, shows the pointer's battery, and changes the pointer's own settings.

## Download (Windows 10 and 11)

### [⬇ Download TSPointerStudio-Setup.exe](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio-Setup.exe)

1. Open the file once it has downloaded. It installs by itself and starts the app.
2. If a blue "Windows protected your PC" box appears, click **More info**, then **Run anyway**.
3. The first time only: in Windows Bluetooth settings, choose **TSPointer** to pair the pointer (no PIN).

The app updates itself when a new version is released.

## Download (Linux)

### [⬇ Download TSPointerStudio.deb](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio.deb) — Ubuntu and Debian

1. Open a terminal in the download folder and install it:

   ```bash
   sudo apt install ./TSPointerStudio.deb
   ```

2. Once only: let the app talk to the pointer, then switch the pointer off and on:

   ```bash
   echo 'KERNEL=="hidraw*", KERNELS=="0005:E502:A111.*", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/70-tspointer.rules
   sudo udevadm control --reload && sudo udevadm trigger
   ```

3. Open **TSPointer Studio** once from the applications menu. From then on it starts with the computer and stays in the background, in the tray.

For other distributions (Fedora, Arch…): [⬇ TSPointerStudio.AppImage](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio.AppImage). Make it executable, then open it; step 2 is the same.

The Linux app does not update itself: to get a new version, download and install it the same way.

## Download (Mac)

### [⬇ Download TSPointerStudio.dmg](https://github.com/mohamedmontser123zz-cpu/tspointer-studio-releases/releases/latest/download/TSPointerStudio.dmg)

One file for both Apple-chip and Intel Macs.

1. Open the file and drag **TSPointer Studio** to the **Applications** folder.
2. The first time, macOS refuses to open the app: open **System Settings → Privacy & Security**, scroll to the bottom, and click **Open Anyway**.
3. The first time only: in Bluetooth settings, choose **TSPointer** to pair the pointer.

The magnifier asks once for permission to record the screen. The Mac app does not update itself: to get a new version, download and install it the same way.

The Mac version is new: it has been tested on GitHub's Macs, but not yet with a real pointer.

---

Smart tech, real craft. — تقنية ذكية.. وصنعة حقيقية
