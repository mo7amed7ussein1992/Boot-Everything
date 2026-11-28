# ⚡ BooT-Everything

### Universal Multi-OS Virtual Boot & ISO / USB / HDD / Folder Tester for Windows (x64)

**Engineered by ENG. Mohamed Hussein — 🇪🇬 Egypt**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D6?style=for-the-badge&logo=windows)](https://github.com/mo7amed7ussein1992/Boot-Everything/releases/latest)
[![Architecture](https://img.shields.io/badge/Architecture-64--bit%20Native-1D4ED8?style=for-the-badge)](https://github.com/mo7amed7ussein1992/Boot-Everything/releases/latest)
[![Made in Egypt](https://img.shields.io/badge/Made%20in-Egypt%20%F0%9F%87%AA%F0%9F%87%AC-CE1126?style=for-the-badge)](https://www.linkedin.com/in/mo7amed7ussein/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ENG.%20Mohamed%20Hussein-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mo7amed7ussein/)
[![Download Latest](https://img.shields.io/badge/Download-BooT--Everything.exe-0284C7?style=for-the-badge&logo=github)](https://github.com/mo7amed7ussein1992/Boot-Everything/releases/latest)

![BooT-Everything Logo](assets/icon_preview_256.png)

---

## ⬇️ Download / التحميل المباشر

👉 **[Download Latest Version (`BooT-Everything.exe`) from Releases](https://github.com/mo7amed7ussein1992/Boot-Everything/releases/latest)**

> **Single Portable Executable (`x64`)** — No installation, no external DLLs, and no extra frameworks required. Simply download and run!

| Edition | Privilege | Recommended For |
| :--- | :--- | :--- |
| **`BooT-Everything.exe`** | Administrator (UAC) | Booting physical **HDD / USB** drives, **CD/DVD**, **ISO**, **Floppy**, and **Folder** |
| **`BootEverything_invoker.exe`** | Standard User (Optional) | Testing **ISO**, **Floppy**, and **Folder** without admin elevation |

---

## 📖 English Overview

**BooT-Everything** is a high-performance, single-file Windows utility with an integrated **BooT Viewer** display engine for testing and booting **Physical HDD/USB drives, CD/DVD drives, ISO images, Floppy images (`.ima`/`.img`/`.vfd`), and unpacked OS folders** instantly inside the application window without restarting your physical PC.

### 🌟 Key Features

1. **🖥️ Integrated BooT Viewer Workspace**
   - Displays the booted OS live inside the **BooT-Everything** window.
   - Instant controls: **Minimize (`_`)** while keeping the VM alive, **Maximize (`□`)**, **Pop Out / Dock** into a detached window, **Ctrl+Alt+Del**, **Reset**, and **Stop**.

3. **🌐 Multi-OS Profiles (Windows / Linux / macOS / Android / BSD)**
   - **`Universal (Win / Linux / macOS / Android)`**: Automatically adapts CPU/ACPI flags for Windows 7–11, Ubuntu/Debian/Kali/Arch/Fedora, FreeBSD, and Rescue ISOs.
   - **`Android x86 / BlissOS / ChromeOS`**: Enables `virtio-gpu-pci` KMS display, `usb-kbd`, `AC97` audio, and non-Hyper-V CPU for Android-x86, Bliss OS, PrimeOS, and FydeOS.
   - **`macOS (OpenCore / Intel x64)`**: Provides `Haswell-noTSX` (`GenuineIntel`), `isa-applesmc`, `e1000-82545em`, `ich9-intel-hda`, and UEFI x64 support for OpenCore / Recovery (`.img`/`.dmg`/`.iso`).
   - **`Linux / BSD Live`**, **`Windows 10 / 11 Boost`**, **`Legacy PC` (DOS / WinXP / Hiren 15)**, and **`Safe Emulation (TCG)`**.

4. **📦 Broad Image & Folder Formats**
   - Supports **Physical HDD/USB**, **CD/DVD**, **`.iso`**, **`.img`**, **`.qcow2`**, **`.vmdk`**, **`.vhd`/`.vhdx`**, **`.dmg`**, **Floppy (`.ima`/`.vfd`)**, and **Unpacked Folders**.
   - Folder mode boots both BIOS (`isolinux.bin`, `eltorito.img`, `etfsboot.com`, `grldr`, `SETUPLDR.BIN`) and UEFI (`efisys.bin`, `boot/grub/efi.img`, `efi.img`) as an instant **Virtual DVD** without creating an `.iso` file.

5. **💽 Optional Virtual Hard Disk (`10 GB` – `256 GB`)**
   - Enable **Attach Virtual Hard Disk** with one click when testing OS installers so Setup detects a target drive using zero-preallocation sparse storage.

6. **🚀 Unlimited RAM & Snapshot Safety**
   - Allocate 2 GB, 4 GB, 8 GB, 16 GB, or up to 64 GB smoothly.
   - Physical disks, USB drives, and disk images are mounted with **Snapshot protection (`snapshot=on`)** so your original media stays untouched.

---

## 🇪🇬 نبذة عن البرنامج بالعربية

**BooT-Everything** هو أداة احترافية متكاملة لنظام ويندوز (**صُنع في مصر 🇪🇬**) تتيح للمستخدمين ومهندسي الصيانة تجربة الإقلاع من **الفلاشات والأقراص الصلبة الحقيقية (HDD/USB)، وأسطوانات CD/DVD، وملفات ISO، وصور الفلوبي، وكذلك المجلدات المفكوكة (Folder)** مباشرةً داخل نافذة البرنامج بدون إعادة تشغيل الجهاز.

تم تطوير البرنامج بالكامل بواسطة **المهندس محمد حسين (ENG. Mohamed Hussein) — مصر**.

### ✨ أبرز المميزات:
- **تشغيل جميع أنظمة التشغيل (`Windows / Linux / macOS / Android`):**
  - دعم **ويندوز** (من DOS وXP وحتى Windows 11/Server).
  - دعم **لينكس وBSD** (Ubuntu، Kali، Debian، Arch، Fedora، Clonezilla، Ventoy، FreeBSD).
  - بروفايل مخصص لـ **Android x86 / BlissOS / PrimeOS / ChromeOS** مع شاشة `virtio-gpu` وصوت `AC97`.
  - بروفايل مخصص لـ **macOS Intel x64 (OpenCore / Recovery)** مع `AppleSMC` وكارت شبكة `e1000-82545em`.
- **دعم واسع لصيغ الصور والأقراص:** الأقراص والفلاشات (`HDD/USB`)، و`CD/DVD`، وصيغ `ISO / IMG / QCOW2 / VMDK / VHD / DMG`، وصور الفلوبي، والمجلدات المفكوكة (`Folder`).
- **شاشة عرض مدمجة (`BooT Viewer`):** تشغيل النظام داخل نافذة البرنامج مع التصغير والتكبير وفصل الشاشة (`Pop Out`) وإرسال `Ctrl+Alt+Del`.
- **إقلاع مباشر من الفولدر بدون إنشاء ملف ISO:** وضع `Folder` يحوّل مجلد الويندوز أو اللينكس أو الأندرويد إلى **Virtual DVD** فوراً بدون استهلاك مساحة الهارد.
- **قرص صلب وهمي اختياري (`Attach Virtual Hard Disk`):** يمكنك تفعيله وتحديد مساحته (`10 GB` إلى `256 GB`) لتجربة التثبيت داخل البرنامج مع حماية كاملة للأقراص الحقيقية (`Snapshot`).

---

## 👤 Author & Contact / المطور والتواصل

- **Developer:** ENG. Mohamed Hussein
- **Country:** 🇪🇬 Egypt (مصر)
- **LinkedIn:** [https://www.linkedin.com/in/mo7amed7ussein/](https://www.linkedin.com/in/mo7amed7ussein/)
- **GitHub:** [@mo7amed7ussein1992](https://github.com/mo7amed7ussein1992)

> **License & Notice:** `BooT-Everything` is distributed publicly as a free prebuilt binary release. Source code is proprietary.
