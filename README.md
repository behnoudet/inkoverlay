<div align="center">

<img src="assets/banner.png" alt="InkOverlay — قلم روی صفحه برای ویندوز" width="100%"/>

# ✏️ InkOverlay — قلم روی صفحه

**برای فارسی‌زبان‌ها و همهٔ کسانی که روی صفحه توضیح می‌دهند**

روی هر برنامه‌ای که باز است بنویس، علامت بزن و توضیح بده — با قلم نوری یا موس،
بدون نصب، با یک فایل سبک حدود ۸۰۰ کیلوبایتی.

[![دانلود نسخهٔ ویندوز](https://img.shields.io/badge/Download-InkOverlay.exe-6366f1?style=for-the-badge&logo=windows)](https://github.com/behnoudet/inkoverlay/releases/latest)
[![نسخه](https://img.shields.io/badge/version-1.0.2-7c5cff?style=for-the-badge)](https://github.com/behnoudet/inkoverlay/releases/latest)
[![Rust](https://img.shields.io/badge/Rust-Win32_%2B_Direct2D-DEA584?style=for-the-badge&logo=rust)](https://www.rust-lang.org)

</div>

---

## این برنامه چه کار می‌کند؟

**InkOverlay** یک برنامهٔ سبک ویندوزی به زبان **Rust** است؛ مثل Epic Pen روی هر
صفحه‌ای که باز باشد می‌آید و با قلم نوری یا موس می‌توانی روی همان صفحه بنویسی،
علامت بزنی و توضیح بدهی. یک نوار ابزار باریک و شناور کنار صفحه می‌نشیند و وقتی
در حالت موس هستی، نوشته‌ها روی صفحه می‌مانند ولی کلیک‌ها به برنامهٔ زیرین می‌رسند.

## ✨ قابلیت‌ها

- 🖊️ **موتور جوهر حرفه‌ای** — رسم آزاد با موتور **perfect-freehand** (همان موتوری
  که پشت tldraw است)؛ فشار واقعی قلم نوری، فشار شبیه‌سازی‌شده برای موس، اسلایدر
  نرمی و پیش‌بینی نوک قلم برای حس نوشتن نرم و دقیق.
- 🎨 **چند مداد** — به‌صورت پیش‌فرض سه مداد جدا، آیکن هر مداد به رنگ خودش؛ کلیک
  دوم روی هر ابزار پنل تنظیمات همان ابزار را باز می‌کند (رنگ، ضخامت، مدل نوک).
- 🖍️ **ماژیک تخت** — مثل نوک ماژیک واقعی، با لبه‌های صاف و سرهای تخت؛ جایی که
  روی خودش برمی‌گردد یکدست پر می‌شود.
- 📐 **ابزارها** — پاک‌کن برش‌زن، خط ساده، پیکان، مستطیل، بیضی و متن.
- 🔤 **متن فارسی و انگلیسی** — فونت **Vazirmatn** داخل خود برنامه است؛ متن
  راست‌به‌چپ و ترکیبی فارسی/انگلیسی/عدد با ترتیب درست رندر می‌شود.
- 🧲 **نوار منعطف** — افقی یا عمودی، چسبیدن صاف و هم‌سطح به هر چهار لبهٔ مانیتور، اسنپ هنگام
  کشیدن، حالت‌های بک‌گراند Solid / Faint / Clear / Blur / Glass و شفافیت دلخواه.
- ⏳ **پاک‌شدن خودکار** — نوشته‌ها بعد از ۳۰ ثانیه، ۱ دقیقه یا ۵ دقیقه نرم محو و
  پاک می‌شوند (قابل خاموش‌کردن).
- 📸 **اسکرین‌شات** — عکس صفحه همراه نوشته‌ها به‌صورت PNG ذخیره می‌شود.
- ⚡ **سبک و سریع** — حدود ۸۰۰ کیلوبایت، بدون نصب، بدون WebView؛ مستقیم با
  Win32 و Direct2D ساخته شده و در حالت بیکار تقریباً هیچ مصرفی ندارد.

## 📷 اسکرین‌شات‌ها

![نوار ابزار چسبیده به سقف مانیتور](assets/screenshots/toolbar-docked.png)

![نوار عمودی با پنل تنظیمات قلم](assets/screenshots/toolbar-vertical.png)

![پنل تنظیمات](assets/screenshots/settings.png)

![ماژیک تخت و خط ساده](assets/screenshots/highlighter-line.png)

![متن فارسی با وزیرمتن](assets/screenshots/persian-text.png)

## 🚀 چطور استفاده کنم؟

۱. از بخش [Releases](https://github.com/behnoudet/inkoverlay/releases/latest) یکی را دانلود کن:
   - **`InkOverlay-Setup.exe`** (پیشنهادی) — نصب‌کننده؛ بدون نیاز به دسترسی ادمین نصب می‌شود، میانبر منوی استارت می‌سازد و از لیست برنامه‌های ویندوز قابل حذف است.
   - **`InkOverlay.exe`** — نسخهٔ پرتابل؛ بدون نصب، فقط اجرا کن.
۲. نوار ابزار بالای صفحه می‌آید و حالت رسم از همان اول روشن است؛ قلم را بردار و
روی هر برنامه‌ای بنویس.
۳. برای کار عادی با برنامه‌ها روی آیکن موس بزن؛ نوشته‌ها می‌مانند و کلیک‌ها عبور
می‌کنند.
۴. کلیک دوم روی ابزار انتخاب‌شده، تنظیمات همان ابزار را باز می‌کند؛ چرخ‌دنده هم
تنظیمات کلی نوار است.

### میانبرها

| میانبر | کار |
|---|---|
| `Ctrl+Alt+D` | روشن/خاموش‌کردن حالت رسم |
| `Ctrl+Alt+H` | مخفی/نمایش نوار ابزار |
| `Ctrl+Alt+S` | ذخیرهٔ اسکرین‌شات با نوشته‌ها |
| `Esc` | خروج از حالت رسم |
| `Ctrl+Z` / `Ctrl+Y` | واگرد / از نو |
| `B` / `M` / `E` / `T` | قلم / ماژیک / پاک‌کن / متن |

## ⚙️ تنظیمات

پنل تنظیمات دو ستونه است: شفافیت و بک‌گراند نوار، اندازهٔ نوار، افقی/عمودی بودن،
چسبیدن به لبه‌های مانیتور، تعداد مدادها (۱ تا ۶)، پاک‌شدن خودکار نوشته‌ها، حلقهٔ
دور نشانگر، مخفی‌شدن خودکار نوار، انتخاب ابزارهای داخل نوار، همیشه‌روی‌صفحه‌بودن
و اجرا همراه ویندوز. همهٔ تنظیمات ذخیره می‌شوند و دفعهٔ بعد همان‌طور برمی‌گردند.

## 🛠️ فناوری

| بخش | فناوری |
|---|---|
| زبان | Rust |
| رابط کاربری | Win32 + Direct2D/DirectWrite (بدون فریم‌ورک و WebView) |
| موتور جوهر | perfect-freehand (پورت Rust) |
| آیکن‌ها | Lucide |
| فونت | Vazirmatn (جاسازی‌شده) |
| ورودی قلم | Windows Pointer API با فشار واقعی |

## ❓ پرسش‌های پرتکرار

**نصب لازم دارد؟**
هر دو حالت هست: نصب‌کننده (`InkOverlay-Setup.exe`) یا نسخهٔ پرتابل
(`InkOverlay.exe`) که بدون نصب اجرا می‌شود.

**روی همهٔ برنامه‌ها می‌نویسد؟**
بله، بوم شفاف تمام‌صفحه روی همهٔ پنجره‌ها می‌نشیند و در حالت موس کلیک‌ها به
برنامهٔ زیرین می‌رسند.

**قلم نوری لازم است؟**
نه، با موس هم کار می‌کند و فشار از روی سرعت حرکت شبیه‌سازی می‌شود؛ با قلم نوری
فشار واقعی خوانده می‌شود.

**تنظیماتم کجا ذخیره می‌شود؟**
در `%APPDATA%\InkOverlay\config.txt` روی سیستم خودت؛ هیچ داده‌ای جایی ارسال نمی‌شود.

**متن فارسی درست نوشته می‌شود؟**
بله، با فونت وزیرمتن جاسازی‌شده و ترتیب راست‌به‌چپ درست، حتی اگر فونت روی
سیستمت نصب نباشد.

## 🗺️ نقشهٔ راه

- [ ] ردّ کف دست (Palm Rejection)
- [ ] متن چندخطی و ویرایش متن ثبت‌شده
- [ ] لایه‌های نوشته و ذخیرهٔ صفحهٔ نوشته‌ها

---

## English

**InkOverlay** is a lightweight Epic Pen-style screen annotation app for Windows,
written in Rust. A slim floating toolbar sits beside whatever is on screen; draw
over any app with a stylus (real pressure via the Windows Pointer API) or mouse,
then flip back to mouse mode while your ink stays visible and clicks pass through.

Freehand ink uses a faithful Rust port of **perfect-freehand** (the engine behind
tldraw) with streamline smoothing, a per-pencil Smoothness slider and optional nib
prediction. Tools: multiple pencil slots (each icon in its own ink colour), a
flat chisel-nib highlighter, splitting eraser, plain line, arrow, rectangle,
ellipse and text — with per-tool settings popovers on second click. The toolbar
can be horizontal or vertical, docks and snaps to monitor edges, and offers
Solid / Faint / Clear / Blur / Glass backgrounds. Ink can auto-clear after
30s / 1min / 5min with a smooth fade. **Vazirmatn** is embedded, so Persian RTL
text and numbers render cleanly out of the box. Undo/redo, PNG screenshot saving,
global hotkeys (`Ctrl+Alt+D/H/S`), tray + taskbar presence.

Built directly on Win32 + Direct2D/DirectWrite — no UI framework, no WebView.
Download from [Releases](https://github.com/behnoudet/inkoverlay/releases/latest):
**InkOverlay-Setup.exe** (recommended, per-user installer, no admin needed) or
**InkOverlay.exe** (portable, no installation).

## مجوز و اعتبارها / License & credits

این پروژه با مجوز MIT منتشر می‌شود. موتور جوهر، پورت Rust از
[perfect-freehand](https://github.com/steveruizok/perfect-freehand) نوشتهٔ Steve Ruiz
است (MIT). آیکن‌ها از پک [Lucide](https://lucide.dev) هستند (ISC). فونت
[Vazirmatn](https://github.com/rastikerdar/vazirmatn) با مجوز SIL OFL 1.1 جاسازی
شده است. متن کامل مجوزها در فایل [LICENSE](LICENSE) آمده است.

MIT licensed. Ink engine: Rust port of perfect-freehand by Steve Ruiz (MIT).
Icons: Lucide (ISC). Font: Vazirmatn (SIL OFL 1.1), embedded. See
[LICENSE](LICENSE) for full texts.
