# Soheyl Sajasi

**Embedded systems & firmware engineer** — ESP32‑S3 · C/C++ · BLE · OTA.

I write firmware that runs on real hardware: motor control, safety interlocks, embedded
web panels, BLE protocols and OTA pipelines — plus the Python and Flutter tooling around
them. Main project: the power‑window controller in [ESP32‑Projects](https://github.com/soheylsajasi22-dotcom/ESP32-Projects).

| | |
|---|---|
| **Focus** | ESP32‑S3 firmware · automotive motor control · BLE / Wi‑Fi |
| **Stack** | C++ (Arduino, PlatformIO) · Python · Dart / Flutter |
| **Contact** | [soheyl.sajasi22@gmail.com](mailto:soheyl.sajasi22@gmail.com) |

---

## Selected work

### Power‑window controller — ESP32‑S3 automotive firmware
[`ESP32-Projects`](https://github.com/soheylsajasi22-dotcom/ESP32-Projects) · C++ · PlatformIO

Controller for a car's power windows: four touch inputs, four relay channels, scene
sequencing, and a Persian web panel compiled into `PROGMEM` so the device ships as a
single binary with no filesystem.

- Four‑layer architecture with explicit invariants: motion logic, safety, position
  estimation, UI.
- Safety behavior enforced in firmware — relays drop on boot, during OTA, and on link
  loss; mandatory dead time between direction changes; hard cap on motor run time;
  brown‑out lock below 9.5 V.
- Position estimated from time with an explicit uncertainty value, calibrated from three
  samples; no position sensor on the vehicle.
- BLE JSON protocol with one‑time auth token and MTU‑aware chunking; OTA with optional
  Basic Auth; mDNS at `pride.local`.
- Diagnostics: per‑relay test, live voltage/current (INA219), 120‑event RAM ring buffer,
  CSV export.
- Ten firmware releases on a dual `app0`/`app1` partition table, so OTA and rollback stay
  available.

### Flutter companion app — BLE control from Android
Line‑delimited JSON over BLE: token auth, base64 log transfer, chunk sizes negotiated
against the connection MTU.

### Multi‑agent trading pipeline — Python
Market data → technical analysis → risk → execution, with the risk stage holding an
absolute veto (daily loss cap, per‑trade cap, no futures, no withdrawals), plus backtesting
and an audit trail.

### Telegram bots and agent tooling
Order‑taking bots, a remote‑control bridge, and a set of prompt‑engineered engineering
agents (architect, QA, security review) wired to MCP tools.

---

## Skills

| Area | Tools |
|---|---|
| Firmware | ESP32‑S3, ESP32, C++, Arduino, PlatformIO, NimBLE, Wi‑Fi, ElegantOTA, NVS, hardware watchdog |
| Hardware | relay drivers (2N2222), INA219 / I²C, TTP223 touch input, power budgeting, brown‑out protection |
| Software | Python, Dart / Flutter, JavaScript, PowerShell, REST, JSON, SQLite |
| Tooling | Git, GitHub Actions, esptool, serial debugging |

---

## دربارهٔ من

مهندس سیستم‌های نهفته و فریم‌ور. کار اصلی‌ام نوشتن فریم‌وری است که روی سخت‌افزار واقعی
اجرا می‌شود: کنترل موتور، قفل‌های ایمنی، پنل وب داخل دستگاه، پروتکل BLE و مسیر OTA —
به‌همراه ابزارهای پایتون و Flutter پیرامون آن.

پروژهٔ اصلی: [کنترلر شیشه‌بالابر خودرو](https://github.com/soheylsajasi22-dotcom/ESP32-Projects)
روی ESP32‑S3، با پنل وب فارسی داخل `PROGMEM`، به‌روزرسانی OTA، پل BLE و تخمین موقعیت
شیشه بدون سنسور موقعیت.

اصول کار:

- ایمنی به‌عنوان بخشی از طراحی: قطع رله در بوت، در OTA و هنگام قطع ارتباط؛ زمان مردهٔ
  اجباری بین تغییر جهت؛ سقف زمان حرکت.
- بدون وابستگی به ابر: پنل و کنترل محلی، لاگ محلی.
- موقعیت به‌صورت تخمین زمانی با عدم‌قطعیت صریح گزارش می‌شود، نه به‌صورت حدس.
- تحویل با نسخه‌بندی: جدول پارتیشن دوگانه، مسیر بازگشت و چانج‌لاگ.

---

<div align="center">

[github.com/soheylsajasi22-dotcom](https://github.com/soheylsajasi22-dotcom) · [soheyl.sajasi22@gmail.com](mailto:soheyl.sajasi22@gmail.com)

</div>
