# DesktopHub v3.1.4

**Ultra-Lightweight, Zero-Idle-GPU Console-Style Desktop Hub & Shell Experience for Windows & Linux**

[![Latest Release](https://img.shields.io/github/v/release/achomi7o7noreply-psplay/DesktopHub?style=for-the-badge&color=6366f1)](https://github.com/achomi7o7noreply-psplay/DesktopHub/releases/latest)
[![Platforms](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-0ea5e9?style=for-the-badge)](https://github.com/achomi7o7noreply-psplay/DesktopHub/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-10%20%28incl.%20Arabic%20RTL%29-10b981?style=for-the-badge)](#global-10-language-support)

> **[Download Latest Release (v3.1.4)](https://github.com/achomi7o7noreply-psplay/DesktopHub/releases/latest)** · **[العربية — الدليل بالعربية](#-دليل-المستخدم-بالعربية-arabic-guide)**

---

## Key Features

- **PS5-Style Console Hub & Smart Auto-Categorization**
  Automatically organizes your desktop games (Steam, Epic Games, standalone `.exe`/`.url`/`.lnk`), AI tools, browsers, social apps, work tools, folders, files, and native Windows System items (`This PC`, `Recycle Bin`, `File Explorer`, `Windows Settings`) with crisp **256×256 native icons**, custom cover art, favorites, drag-and-drop recategorization, and unlimited custom tabs.
- **10 Global Languages with Full Native Arabic RTL** <a id="global-10-language-support"></a>
  Instant zero-lag switching across all open windows (`Hub`, `Floating Pill`, `Quick Drawer`) with automatic OS language detection on first run:
  `English` · `العربية (RTL)` · `Türkçe` · `Español` · `Français` · `Deutsch` · `Русский` · `Português` · `简体中文` · `日本語`
- **Full Shell Mode (100% Safe) + Customizable Dock**
  Transform your desktop into an edge-to-edge fullscreen Hub that safely hides the native taskbar (and optionally desktop icons) while active — protected by a **Zero-RAM external Rust Watchdog** that immediately restores your OS shell even after a forced Task Manager kill, plus a **100% clean uninstaller** that leaves zero files or caches behind. Includes a built-in customizable Dock (**Bottom / Left / Top**, **Auto-Hide**, pinned apps, live running-window switcher with minimize/close controls, and quick volume/media controls) plus a deadlock-free **In-Game / In-App Quick Overlay Drawer**.
- **Live System Monitor & Task Manager**
  Monitor real-time **CPU** (total & per-core load, clock, temp, power, voltage), **GPU** (utilization, core/memory clocks, temp, power, voltage, dedicated **VRAM**), **RAM** (`%`, `MB`, `GB`), running processes with safe End Task protection, and DesktopHub's own live CPU/RAM/VRAM self-footprint.
- **True Zero-GPU Mode for Weak PCs & 0.0% Hidden GPU**
  - **Ultra-Light (Zero-GPU):** Literal `0.0%` GPU and `0 MB` VRAM via pure CPU software rendering (`--disable-gpu`) — automatically selected on first run for `<= 2 GB` VRAM / integrated GPUs.
  - **Balanced (Default):** `0.0%` GPU when hidden or idle via WebView suspension and DOM unmount, with hardware acceleration only during active interaction.
  - **High-FPS / Full Visuals:** Optional frosted glass blur, ambient card glows, and live particle motion.
- **Laptop Battery Saver & Crash Guard**
  - **Auto Laptop Battery-Saver:** Automatically pauses animated wallpapers, throttles telemetry to 5s, disables non-essential effects, and keeps sleeping laptop dGPUs off when unplugged.
  - **2-Strike Crash Guard:** If two consecutive launches fail to initialize graphics, DesktopHub automatically recovers into **Zero-GPU Safe Mode** (you can also hold `Shift` during launch or pass `--safe-gpu`).
- **Animated & Dynamic Wallpapers with Independent Audio Control**
  Choose Theme gradients, Static images (with *Follow Hovered Game Artwork*), Auto-Slideshow, GPU-friendly built-in presets (*Ambient Nebula*, *Subtle Particles*), or custom video/animated wallpapers (`.mp4`, `.webm`, `.mov`, `.mkv`, `.gif`, `.webp`) with independent mute/volume, auto-mute on game launch, and automatic pause when hidden.
- **Universal Plug-and-Play Controller Support**
  Native support for **PS5 DualSense**, **PS4 DualShock**, **Xbox**, **Nintendo Switch Pro**, and generic gamepads with automatic button-prompt detection and customizable global combos.
- **5 Built-In Themes, Custom SFX Packs, Profile Backup & Auto-Updater**
  Includes *PS5 Cosmic Glass*, *Obsidian Minimal*, *Cyber Neon*, *Nord Frost*, and *Crimson Carbon*, custom UI sound effects (`.wav`/`.mp3`/`.ogg`), one-click `.json` Profile Export/Import, and built-in GitHub Releases Auto-Updater.

---

## Keyboard & Controller Shortcuts

| Action | Keyboard | PlayStation | Xbox | Nintendo Switch |
| :--- | :--- | :--- | :--- | :--- |
| **Toggle Hub ↔ Desktop** | `Ctrl + Alt + Space` | `Share + L1 + R1` | `View + LB + RB` | `- + L + R` |
| **Quick Overlay Drawer** | `Ctrl + Alt + Tab` *(or `Ctrl + Alt + D`)* | `L2 + R2 + Options` | `LT + RT + Menu` | `ZL + ZR + +` |
| **Navigate Cards** | `↑` `↓` `←` `→` | D-Pad / Left Stick | D-Pad / Left Stick | D-Pad / Left Stick |
| **Launch Selected Item** | `Enter` | `✕` | `A` | `B` |
| **Back / Return to Desktop** | `Esc` | `○` | `B` | `A` |
| **Quick Search** | `Ctrl + K` / `/` / *Type anywhere* | `△` | `Y` | `X` |
| **Item Context Menu** | `Right-Click` / `Shift + F10` | `□` | `X` | `Y` |
| **Switch Category Tabs** | `Tab` / `Shift + Tab` | `L1` / `R1` | `LB` / `RB` | `L` / `R` |
| **Open Settings** | Settings Icon | `Options` | `Menu / Start` | `+` |
| **Force Zero-GPU Safe Mode** | Hold `Shift` at launch *(or `--safe-gpu`)* | — | — | — |

---

## Download & Installation

Download the latest compiled release directly from **[GitHub Releases](https://github.com/achomi7o7noreply-psplay/DesktopHub/releases/latest)**:

### Windows (x64 — Windows 10 / 11)
1. **Standard Installer (Recommended):** Download and run **`DesktopHub_3.1.4_x64-setup.exe`**. It installs DesktopHub cleanly for your user account, creates Start Menu / Desktop shortcuts, and automatically ensures Microsoft Edge WebView2 Runtime is available.
2. **Portable Edition:** Download **`DesktopHub_3.1.4_x64-portable.exe`** and run it from any folder (no installation required; you can create a Desktop shortcut anytime inside *Settings → Backup/Info*).

### Linux (x64)
1. **AppImage (Universal):** Download the `.AppImage` from Releases, make it executable (`chmod +x DesktopHub_*.AppImage`), and launch it.
2. **Debian / Ubuntu (`.deb`):** Download the `.deb` package from Releases and install it via `sudo apt install ./DesktopHub_*.deb` or your software center.

---

<div dir="rtl">

## دليل المستخدم بالعربية (Arabic Guide)

**تطبيق DesktopHub v3.1.4 — واجهة سطح مكتب ذكية خفيفة جداً بأسلوب الكونسول (PS5) مع استهلاك 0.0% للكرت الرسومي في الخلفية لنظامي ويندوز ولينكس.**

### أبرز المميزات

- **واجهة كونسول أنيقة وتصنيف تلقائي ذكي:** يجمع ألعابك (Steam و Epic Games واختصارات `.url` و `.lnk`)، وأدوات الذكاء الاصطناعي، والمتصفحات، وتطبيقات التواصل، والملفات، وعناصر النظام (`This PC` و `Recycle Bin` و `File Explorer`) بأيقونات أصلية فائقة الدقة **256×256**، مع إمكانية تعيين أغلفة مخصصة وإنشاء تبويبات خاصة والسحب والإفلات.
- **دعم 10 لغات عالمية مع دعم كامل للغة العربية (RTL):** تبديل فوري بدون أي تجميد عبر جميع النوافذ مع اكتشاف تلقائي للغة النظام عند التشغيل الأول (`العربية`، `English`، `Türkçe`، `Español`، `Français`، `Deutsch`، `Русский`، `Português`، `简体中文`، `日本語`).
- **وضع سطح المكتب الكامل الآمن 100% + شريط Dock قابل للتخصيص:** إخفاء آمن لأيقونات سطح المكتب وشريط المهام أثناء استخدام المركز مع حارس استعادة تلقائي في Rust يضمن عودة النظام دائماً عند الإغلاق أو الأعطال، مع شريط سفلي/جانبي/علوي مدمج، مبدّل للنوافذ المفتوحة، تحكم سريع بالصوت والوسائط، ودرج سريع فوق الألعاب.
- **مراقب النظام ومدير المهام المباشر:** عرض لحظي للمعالج CPU (الاستخدام، الأنوية، التردد، الحرارة، الطاقة، الجهد)، وبطاقة الرسوميات GPU وذاكرة VRAM، والذاكرة العشوائية RAM (`%` / `MB` / `GB`)، واستهلاك التطبيق نفسه، مع إدارة العمليات الجارية بأمان.
- **وضع Zero-GPU للأجهزة الضعيفة (0.0% GPU / 0 MB VRAM):** يعمل بالكامل على المعالج للأجهزة ذات الكروت المدمجة أو الضعيفة، بينما يستهلك الوضع المتوازن `0.0% GPU` تماماً عند إخفاء الواجهة.
- **توفير بطارية اللابتوب وحارس الأعطال (Crash Guard):** إيقاف تلقائي للخلفيات المتحركة وتقليل استهلاك البطارية عند فصل الشاحن، مع انتقال تلقائي للوضع الآمن بدون GPU عند فشل تشغيل الرسوميات مرتين متتاليتين.
- **خلفيات ديناميكية ومتحركة مع تحكم مستقل بالصوت:** دعم الصور الثابتة، عرض الشرائح، متابعة غلاف اللعبة المحددة، وخلفيات الفيديو والصور المتحركة (`.mp4` / `.webm` / `.gif`) مع كتم تلقائي عند تشغيل الألعاب.
- **دعم شامل لوحدات التحكم + 5 مظاهر مدمجة + تحديث تلقائي:** دعم فوري لأذرع PS5 DualSense و PS4 و Xbox و Switch Pro، مع 5 مظاهر احترافية ونسخ احتياطي للإعدادات بملف JSON وتحديث تلقائي عبر GitHub Releases.

### الاختصارات السريعة

| الإجراء | لوحة المفاتيح | PlayStation | Xbox |
| :--- | :--- | :--- | :--- |
| **التبديل بين المركز وسطح المكتب** | `Ctrl + Alt + Space` | `Share + L1 + R1` | `View + LB + RB` |
| **فتح الدرج السريع فوق الألعاب** | `Ctrl + Alt + Tab` (أو `Ctrl + Alt + D`) | `L2 + R2 + Options` | `LT + RT + Menu` |
| **التنقل والتشغيل** | الأسهم + `Enter` | الأسهم + `✕` | الأسهم + `A` |
| **البحث السريع** | `Ctrl + K` أو اكتب مباشرة | `△` | `Y` |
| **قائمة الخيارات (الغلاف والتثبيت)** | نقر بالزر الأيمن | `□` | `X` |
| **التبديل بين التبويبات** | `Tab` | `L1` / `R1` | `LB` / `RB` |
| **الوضع الآمن بدون GPU** | الضغط المستمر على `Shift` عند الفتح | — | — |

### التنزيل والتثبيت

قم بتنزيل أحدث إصدار جاهز من صفحة **[الإصدارات (Releases)](https://github.com/achomi7o7noreply-psplay/DesktopHub/releases/latest)**:

- **ويندوز (المثبّت القياسي — موصى به):** نزّل وشغّل `DesktopHub_3.1.4_x64-setup.exe`.
- **ويندوز (النسخة المحمولة بدون تثبيت):** نزّل وشغّل `DesktopHub_3.1.4_x64-portable.exe` مباشرة.
- **لينكس:** نزّل ملف `.AppImage` أو `.deb` من صفحة الإصدارات.

</div>

---

## License

DesktopHub is proprietary software. Official unmodified binaries may be downloaded and used in accordance with [LICENSE](LICENSE). Source code redistribution is strictly prohibited.

**© 2026 ACHOMI707 — All Rights Reserved**
