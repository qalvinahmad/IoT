<p align="center">
  <img src="assets/icon.png" width="96" alt="SmartCat logo" />
</p>

<h1 align="center">SmartCat — IoT Cat Cage Dashboard</h1>

<p align="center"><b>A real-time web dashboard to monitor and control an automated IoT cat cage: temperature, humidity, ammonia, fans, lamps, heater and feeder.</b></p>

<p align="center">
  <img alt="Platform: Web" src="https://img.shields.io/badge/platform-Web%20(desktop%20%2B%20mobile)-A855F7" />
  <img alt="Next.js 15" src="https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white" />
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Auth%20%2B%20Postgres%20%2B%20Realtime-3FCF8E?logo=supabase&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Vercel" src="https://img.shields.io/badge/Hosted%20on-Vercel-000000?logo=vercel&logoColor=white" />
</p>

> 🇮🇩 **Ringkasan:** SmartCat adalah dasbor web untuk kandang kucing otomatis berbasis IoT: memantau suhu, kelembapan dan amonia, serta menyalakan atau mematikan kipas pendingin, kipas exhaust, lampu penerangan, lampu pemanas dan pakan otomatis dari jarak jauh secara real-time. Repositori ini adalah *showcase* publik; kode sumber bersifat privat.

<p align="center">
  <img src="assets/promo.gif" width="800" alt="SmartCat walkthrough: dashboard, device pages, auto mode and changelog" />
</p>

## Preview

| | | |
|:---:|:---:|:---:|
| <img src="assets/preview-1.png" width="280" alt="Dashboard" /><br/>Dashboard | <img src="assets/preview-2.png" width="280" alt="Sign in" /><br/>Sign in | <img src="assets/preview-3.png" width="280" alt="Heating lamp with temperature and humidity" /><br/>Heating & temperature |
| <img src="assets/preview-4.png" width="280" alt="Exhaust fan with air quality" /><br/>Exhaust & air quality | <img src="assets/preview-5.png" width="280" alt="Automatic mode" /><br/>Automatic mode | <img src="assets/preview-6.png" width="280" alt="Device changelog" /><br/>Changelog |

## About

SmartCat is the control panel of an automated cat cage. A microcontroller in the cage reports its sensor
readings to the cloud and follows the switch states it finds there; this web app is where the owner
watches the cage and takes over when needed. Every switch change is shared live, so the dashboard, the
device pages and the hardware always agree on what is on.

## Features

- **Live sensor readings**: temperature (with a high / normal / low indicator), humidity and ammonia
  (MQ-135, ppm), each with the time of the last update.
- **Remote device control**: cooling fan, exhaust fan, lighting lamp, heating lamp and the automatic
  feeder, each with its own page and an animated status when it is running.
- **Real-time sync**: device states update instantly across open screens through Supabase Realtime.
- **Automatic mode**: one switch hands control to the cage's automation rules (for example, the fan runs
  above 30 °C), with light-intensity statistics.
- **Activity changelog**: a history of every device switched on or off.
- **Accounts**: email and password sign-in, a profile page, and a log of logins and dashboard visits;
  signed-out visitors are sent back to the sign-in page.
- **Responsive**: desktop layout with a floating dock, and a mobile layout with stacked cards.

## Tech stack

| Area | Technology |
| --- | --- |
| Front end | Next.js 15 (App Router), React 19, JavaScript |
| Backend | Supabase: Auth, Postgres REST, Realtime |
| UI | Tailwind CSS, Radix UI, Framer Motion, Lottie animations, Sonner toasts, Tabler icons |
| Quality | ESLint with zero warnings, Vitest unit tests |
| Hosting | Vercel with security headers (CSP, HSTS and more) |

## Architecture

```
IoT cage (microcontroller + sensors, relays, feeder servo)
        │  writes readings · reads switch states
        ▼
Supabase: Postgres (readings, device states, logs) · Auth · Realtime
        ▲
        │  REST + Realtime (WebSocket)
Next.js web dashboard (desktop + mobile)
 ├─ Dashboard: sensors, temperature status, all device switches
 ├─ Device pages: fan, exhaust, lamp, heater, feeder, automatic mode
 └─ Changelog and profile
```

## Screenshots

Desktop (1440 × 900) and mobile (390 × 844):

| Desktop | Mobile |
|:---:|:---:|
| <img src="assets/screenshots/03-dashboard-desktop.png" width="480" alt="Dashboard" /> | <img src="assets/screenshots/03-dashboard-mobile.png" width="200" alt="Dashboard on mobile" /> |
| <img src="assets/screenshots/04-cooling-fan-desktop.png" width="480" alt="Cooling fan" /> | <img src="assets/screenshots/04-cooling-fan-mobile.png" width="200" alt="Cooling fan on mobile" /> |
| <img src="assets/screenshots/06-lighting-lamp-desktop.png" width="480" alt="Lighting lamp" /> | <img src="assets/screenshots/07-heating-temperature-mobile.png" width="200" alt="Heating lamp on mobile" /> |
| <img src="assets/screenshots/08-feeder-desktop.png" width="480" alt="Feeder" /> | <img src="assets/screenshots/10-changelog-mobile.png" width="200" alt="Changelog on mobile" /> |
| <img src="assets/screenshots/11-profile-desktop.png" width="480" alt="Profile" /> | <img src="assets/screenshots/09-auto-mode-light-mobile.png" width="200" alt="Automatic mode on mobile" /> |

The full set is in [`assets/screenshots`](assets/screenshots). All images come from the production
build with clearly **fictional sample data** (demo accounts and readings); no real user data is shown.
Full-resolution files and the walkthrough video are also in the
[Google Drive showcase folder](https://drive.google.com/drive/folders/1n2nl7yL5K3S8gQYxXTd75AHzmkQnV1k6).

## Demo

- **Live app:** [iot-psi-fawn.vercel.app](https://iot-psi-fawn.vercel.app) (sign-in requires an owner account)
- **Walkthrough video (MP4):** [Google Drive](https://drive.google.com/file/d/1Avh6KderiJp1RrXKk8IPqqrhUErXIBCA/view)

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
technical review; please get in touch through GitHub.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Contact

GitHub: [@qalvinahmad](https://github.com/qalvinahmad)

## License

The text and images in this showcase repository are © 2026 Alvin Ahmad, shared for portfolio
viewing. The application source code is private and is not licensed through this repository.
