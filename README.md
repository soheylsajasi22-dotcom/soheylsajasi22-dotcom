<div align="center">

<!-- ═══════════════ HERO ═══════════════ -->

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=28&pause=900&color=2F81F7&center=true&vCenter=true&width=720&lines=Soheyl+Sajasi;Embedded+Systems+%26+Firmware+Engineer;ESP32-S3+%7C+C%2B%2B+%7C+BLE+%7C+OTA;I+build+things+that+touch+real+hardware" alt="Soheyl Sajasi" />

<h3>Embedded Systems &amp; Firmware Engineer</h3>

<p>
<b>ESP32‑S3 · C/C++ · BLE · Wi‑Fi · OTA · Python · Flutter</b><br/>
<i>Automotive control systems · safety‑critical firmware · full‑stack IoT</i>
</p>

[![GitHub](https://img.shields.io/badge/GitHub-soheylsajasi22--dotcom-181717?style=for-the-badge&logo=github)](https://github.com/soheylsajasi22-dotcom)
[![Email](https://img.shields.io/badge/Email-soheyl.sajasi22%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:soheyl.sajasi22@gmail.com)

</div>

---

## 👋 About

I build **firmware that runs on real cars** — not demos. My main project is a power‑window
controller for a Pride 1389, running on an ESP32‑S3, with a Persian web panel embedded entirely
in `PROGMEM`, OTA updates, a BLE bridge, and position estimation **without any position sensor**.

What I care about:

- **Safety is a design input, not a feature.** Relays drop on boot, on OTA, and on link loss. There is a mandatory dead‑time between direction changes and a hard cap on motor run time.
- **No cloud.** Local panel, local BLE, local logs. If the internet dies, the car still works.
- **Accuracy you can measure.** Position is a time‑based estimate with an explicit uncertainty (σ), not a guess.
- **Ship it.** Ten firmware releases, a rollback path, and a changelog that says what actually broke.

---

## 🛠 Tech stack

<table>
<tr>
<td valign="top" width="50%">

**Embedded / firmware**
`ESP32-S3` `ESP32` `C++` `Arduino` `PlatformIO`
`NimBLE (BLE)` `Wi-Fi` `ElegantOTA` `NVS`
`FreeRTOS tasks` `hardware watchdog`

**Hardware / EE**
`relay drivers (2N2222)` `INA219 over I²C`
`TTP223 touch input` `buck converter`
`brown-out protection` `pin budgeting`

</td>
<td valign="top" width="50%">

**Software**
`Python` `Dart / Flutter` `JavaScript`
`PowerShell` `Bash` `REST APIs` `JSON`
`multi-agent systems` `SQLite`

**Tooling**
`Git / GitHub` `GitHub Actions (CI)`
`esptool` `serial debugging` `OTA flashing`
`OpenCode` `MCP` 

</td>
</tr>
</table>

---

## 🚀 Featured work

### 🚗 Pride Window Controller — ESP32‑S3 automotive firmware
> Source: [`ESP32-Projects`](https://github.com/soheylsajasi22-dotcom/ESP32-Projects)

A complete retrofit controller for a car's power windows: two motors, four touch inputs,
scene queue, and a phone UI — on a board the size of a matchbox.

| | |
|---|---|
| **Architecture** | 4 layers + explicit invariants (I1–I6): motion logic, safety, estimation, UI |
| **Position model** | time‑based estimate with uncertainty σ, calibrated from the median of 3 samples |
| **Scenes** | `close` `open` `vent` `park` `safety` — never two motors at once |
| **UI** | full Persian, mobile‑first web panel compiled into `PROGMEM` (no filesystem) |
| **Connectivity** | BLE JSON protocol with one‑time auth token + MTU‑aware chunking, mDNS `pride.local` |
| **Updates** | OTA with optional Basic Auth; relays are cut during every flash |
| **Diagnostics** | live touch inputs, per‑relay test, voltage/current/power, 120‑event ring buffer, CSV export |
| **Proven** | 10 firmware releases, dual `app0`/`app1` partition table, rollback path |

<details>
<summary><b>Hardware notes</b> — pin map, sensors, power</summary>

- Touch inputs on GPIO 4/5/6/7 via TTP223 (direct TTL, no library)
- Four relay channels on GPIO 15/16/17/18, low‑side driven by 2N2222
- INA219 on I²C (SDA 8 / SCL 9) for live current and voltage
- Brown‑out lock below 9.5 V; motor speed compensated against battery sag
- GPIO 19/20 reserved for native USB — the pin budget is enforced in code

</details>

### 📱 Flutter companion app — BLE control from Android
Chat‑style UI over a line‑delimited JSON protocol: token auth, base64 log transfer,
chunking sized against the negotiated MTU. Designed to feel like a messenger, not a
control panel.

### 🤖 Autonomous multi‑agent trading system
A modular pipeline (market intelligence → technical analysis → risk → execution) where the
**risk agent holds an absolute veto**: 2% daily loss cap, 0.5% per trade, no futures, no
withdrawals. Includes backtesting, an audit trail, and a self‑learning loop.

### 💬 Telegram bots & agent tooling
Order‑taking bots, a bridge for remote control, and a set of prompt‑engineered agents
(architect, QA, security auditor, firmware engineer) with MCP tool integration.

---

## 📊 GitHub

<div align="center">

[![Public repos](https://img.shields.io/github/repo-count/soheylsajasi22-dotcom?style=flat-square&label=repos&color=2F81F7)](https://github.com/soheylsajasi22-dotcom?tab=repositories)
[![Followers](https://img.shields.io/github/followers/soheylsajasi22-dotcom?style=flat-square&color=2F81F7)](https://github.com/soheylsajasi22-dotcom)
[![Last commit](https://img.shields.io/github/last-commit/soheylsajasi22-dotcom/ESP32-Projects?style=flat-square&label=last%20commit&color=2F81F7)](https://github.com/soheylsajasi22-dotcom/ESP32-Projects)

</div>

> **Currently building:** the next firmware revision of the window controller, and a
> safety‑review pass over the relay interlock logic.

---

## 🇮🇷 دربارهٔ من

مهندس سیستم‌های نهفته و فریم‌ور. کارم ساختن چیزهایی است که به **سخت‌افزار واقعی** وصل می‌شوند،
نه دمویی که فقط روی میز کار می‌کند.

پروژهٔ اصلی‌ام **کنترلر شیشه‌بالابر خودرو** روی ESP32‑S3 است: پنل وب فارسی که کاملاً داخل
فریم‌ور جا گرفته، به‌روزرسانی OTA، پل BLE، و **تخمین موقعیت شیشه بدون هیچ سنسور موقعیت**.

اصول کاری من:

- **ایمنی، ورودیِ طراحی است.** رله‌ها در بوت، در OTA و هنگام قطع ارتباط آزاد می‌شوند؛ زمان مردهٔ اجباری بین تغییر جهت و سقف زمان حرکت وجود دارد.
- **بدون ابر.** پنل محلی، BLE محلی، لاگ محلی — قطع اینترنت خودرو را از کار نمی‌اندازد.
- **دقتِ قابل اندازه‌گیری.** موقعیت یک تخمین زمانی با عدم‌قطعیت صریح (σ) است، نه حدس.
- **تحویل.** ده نسخهٔ فریم‌ور، مسیر بازگشت، و چانج‌لاگی که می‌گوید واقعاً چه چیزی خراب شد.

---

<div align="center">

<i>Open to embedded / firmware roles and freelance hardware work.</i><br/>
<b>→ <a href="https://github.com/soheylsajasi22-dotcom">github.com/soheylsajasi22-dotcom</a></b>

</div>
