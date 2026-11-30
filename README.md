# HamzaOS

**© 2026 Hamza Jabbar Hussein Al-Bajlan (حمزه جبار حسين الباجلان). All rights reserved.**

HamzaOS is an operating system with its own kernel, written from scratch (it is not Linux and not Windows).
It boots from a USB stick on normal PCs (UEFI, 64-bit) and can be installed on the internal disk.

![Desktop](screenshots/desktop.png)

## Download

Get the latest version from the **Releases** page of this repository: `HamzaOS-H158.7-USB.zip`.

## Install on a USB stick

1. Unzip the file. You get `HamzaOS-H158.7-USB.img`.
2. Open **Rufus**, choose the USB stick (4 GB or more — everything on it will be erased).
3. Press **SELECT**, pick the `.img` file, then **START**. If asked, choose **DD Image**.
4. Restart the PC, open the boot menu (F9 or Esc on HP laptops) and choose the USB stick (UEFI).
5. In the terminal type `uname` — it should show `HamzaOS H158.7`.

**Install on the internal disk** (this erases that disk): in the terminal type `install-os`, follow the steps, and type `ERASE` to confirm.
**Update an installed system** from a newer USB stick: `update`, then `update yes`.

## What is inside

- Own 64-bit kernel: multi-core (SMP), NVMe / AHCI / USB storage, USB keyboard and mouse, HD Audio, networking (TCP/IP, TLS).
- Desktop with windows, dock, Arabic and English interface (right-to-left support), file manager, settings, store, terminal.
- **Hamza Guard**: checks system files at boot, reports tampering and can repair it (`guard`, `guard scan`, `guard repair`).
- Detailed error reports in `/home/reports` — a crashing program is stopped alone, the system keeps running.
- Signed system images (signature name **HamzaJabbarH101OS**).
- Web browser (based on the open-source Ladybird engine), with audio and video (Opus, Vorbis, FLAC, WAV, VP8, VP9).

![Browser](screenshots/browser-wikipedia.png)

## Status

HamzaOS is in active development. Tested on an HP laptop and in QEMU. Some sites and features are not complete yet.

## License

HamzaOS is **not open source**. You may download and run official, unmodified copies for personal use.
Copying, modifying, redistributing or selling it is not allowed without written permission. See [LICENSE](LICENSE).

Third-party components used inside HamzaOS and their licenses are listed in [CREDITS.txt](CREDITS.txt),
with the full license texts in the [licenses](licenses) folder.

---

# نظام HamzaOS

**© 2026 حمزه جبار حسين الباجلان. كل الحقوق محفوظة.**

HamzaOS نظام تشغيل بنواة خاصة مكتوبة من الصفر (مو لينكس ومو ويندوز).
يشتغل من فلاشة على الحاسبات العادية (UEFI، 64 بت)، وينزل على القرص الداخلي.

## التحميل

نزّل آخر نسخة من صفحة **Releases** بهذا المستودع: `HamzaOS-H158.7-USB.zip`.

## التنصيب على فلاشة

1. فك الضغط، يطلعلك `HamzaOS-H158.7-USB.img`.
2. افتح برنامج **Rufus** واختار الفلاشة (4 غيغا أو أكثر، كل شي بيها ينمسح).
3. اضغط **SELECT** واختار ملف `.img`، بعدين **START**، وإذا سألك اختار **DD Image**.
4. طفّي وشغّل الحاسبة، افتح قائمة الإقلاع (F9 أو Esc بأجهزة HP) واختار الفلاشة (UEFI).
5. بالطرفية اكتب `uname`، لازم يطلع `HamzaOS H158.7`.

**التنصيب على القرص الداخلي** (يمسح ذاك القرص): بالطرفية اكتب `install-os` واتبع الخطوات، واكتب `ERASE` للتأكيد.
**التحديث** من فلاشة بيها نسخة أحدث: `update` بعدين `update yes`.

## الرخصة

HamzaOS **مو مفتوح المصدر**. مسموح تحميل وتشغيل النسخ الرسمية بدون تعديل للاستخدام الشخصي.
النسخ أو التعديل أو إعادة النشر أو البيع ممنوع بدون إذن مكتوب. التفاصيل بملف [LICENSE](LICENSE).

المكتبات الخارجية الموجودة داخل النظام ورخصها مكتوبة بملف [CREDITS.txt](CREDITS.txt)، ونصوص الرخص كاملة بمجلد [licenses](licenses).
