# TailAdmin - Free Tailwind Admin Dashboard Template

template admin dashboard gratis pake tailwind css, cocok buat bikin backend, web app, dan dashboard admin.

![TailAdmin Dashboard Preview](./banner.png)

## Overview

template ini punya komponen ui dan layout penting buat bikin admin dashboard yang kaya fitur. pake:

- html
- alpine.js
- tailwind css
- webpack (buat bundling)

### Quick Links

- [Visit Website](https://tailadmin.com)
- [Documentation](https://tailadmin.com/docs)
- [Demo HTML Version](https://demo.tailadmin.com/)
- [Download](https://tailadmin.com/download)
- [Figma Design File Community Edition](https://www.figma.com/community/file/1463141366275764364)
- [Get PRO Version](https://tailadmin.com/pricing)

### Demos

- [Free Version](https://free-demo.tailadmin.com/)
- [Pro Version](https://demo.tailadmin.com)

### Other Versions

- [Next.js Version](https://github.com/TailAdmin/free-nextjs-admin-dashboard)
- [React.js Version](https://github.com/TailAdmin/free-react-tailwind-admin-dashboard)
- [Vue.js Version](https://github.com/TailAdmin/vue-tailwind-admin-dashboard)
- [Angular Version](https://github.com/TailAdmin/free-angular-tailwind-dashboard)
- [Laravel Version](https://github.com/TailAdmin/tailadmin-laravel)

## Installation

### Prerequisites

- Node.js 18.x atau lebih baru

### Cloning the Repository

```bash
git clone https://github.com/TailAdmin/tailadmin-free-tailwind-dashboard-template.git
```

windows user: taruh repo di root drive kalo ada masalah saat clone.

1. Install dependencies:

   ```bash
   npm install
   # atau
   yarn install
   ```

2. Start dev server:

   ```bash
   npm run start
   # atau
   yarn start
   ```

## Components

template awal buat bikin dashboard web pake html, alpine.js, dan tailwind css. ada:

- sidebar yang bagus dan accessible
- komponen visualisasi data
- halaman profile dan 404 bawaan
- tabel dan chart (line dan bar)
- form auth dan input elemen
- alerts, dropdowns, modals, buttons, dan lain-lain
- dark mode

## Feature Comparison

### Free Version

- 1 Unique Dashboard
- 30+ dashboard components
- 50+ UI elements
- Basic Figma design files
- Community support

### Pro Version

- 7 Unique Dashboards: Analytics, Ecommerce, Marketing, CRM, Stocks (more coming soon)
- 500+ dashboard components and UI elements
- Complete Figma design system file
- Email support

baca fitur dan harga pro di [pricing page](https://tailadmin.com/pricing).

## Update Logs

### Version 2.5.1 - [November 17, 2026]

- ganti label sidebar widget jadi "Purchase Now" dan rapihin spacing header sidebar.
- ganti icon mata filled jadi stroke di password toggles, inputs, dan dropzone preview.
- update halaman 404 dan ukuran title countdown timer.
- sembunyiin native dropdown arrow di country select nomor telepon.
- perbaiki RTL support buat ApexCharts dan `flatpickr` calendars.

### Version 2.5.0 - [October 26, 2026]

- tambah HR dashboards baru.
- integrate `@tanstack/alpine-table` buat interaksi tabel yang kuat.
- update AI Assistant pages pake shared layout.
- pindah AI Settings pages ke subpage tersendiri.
- update halaman error 404 pake clean redirect handling.
- pecah page template yang monolitik jadi reusable, modular Alpine.js partials dan UI elements.
- modularize ApexCharts partials.
- kurangi custom CSS variables dan color tokens.
- tambah micro-animasi pake `tw-animate-css`.
- integrate `@alpinejs/focus` buat dialog, modals, dan keyboard focus trapping yang accessible.
- optimasi Webpack asset compilation.
- update core libraries termasuk Alpine.js plugins, FullCalendar, dan Swiper.

### Version 2.4.0 - [September 13, 2026]

- tambah Internationalization (Multi Language) support.
- update semua style template support RTL.
- tambah Yearly View di halaman calendar.
- tambah komponen yang diminta dan perbaiki masalah accessibility.
- update project structure dan composition biar gampang diadaptasi.
- tambah AGENTS.md biar gampang kerja sama ama AI Agents.
- update semua package ke versi terbaru. hapus package yang nggak dipake.

### Version 2.3.1 - [May 23, 2026]

- tambah AI Settings page buat ngatur model, key, dan token limits.
- tambah Maps page pake MapLibre GL, Leaflet, dan iframe styles.
- tambah Vector Maps page pake AmCharts 5 geodata (World & USA).
- tambah Radar Charts page pake 3 format unik.
- tambah Radial Progress Charts page pake 4 custom layout template.
- tambah Bar Charts Five & Six dan Pie Charts Four & Five.

### Version 2.3.0 - [April 28, 2025]

- tambah AI Dashboard pake token usage dan revenue tracking.
- tambah Sales Dashboard pake retention dan multi-channel analytics.
- tambah Finance Dashboard pake cashflow dan balance management.
- tambah 6 Layout variations baru buat fleksibilitas UI yang lebih baik.
- integrate Advanced Data Visualization pake 7+ chart type baru.

### Version 2.0.1 - [February 27, 2025]

#### Update Overview

- upgrade ke Tailwind CSS v4 buat performa dan efisiensi lebih baik.
- update class usage supaya cocok sama syntax dan fitur terbaru.
- ganti class yang deprecated dan optimasi styles.

#### Next Steps

- jalankan npm install atau yarn install buat update dependencies.
- cek ada style changes atau compatibility issues nggak.
- lihat Tailwind CSS v4 [Migration Guide](https://tailwindcss.com/docs/upgrade-guide) kalo perlu.
- update ini biar project tetep up-to-date sama Tailwind terbaru.

### Version 2.0.0 - [February 2025]

Major update dengan redesign comprehensif dan fitur baru.

#### Major Improvements

- complete UI redesign semua page dan components
- UI yang lebih baik
- responsiveness dan accessibility yang lebih baik
- fitur baru: collapsible sidebar, chat, dan calendar
- update data visualization components

#### New Features

- redesign dashboards (Ecommerce, Analytics, Marketing, CRM)
- navigation yang lebih baik pake header dan breadcrumbs baru
- table components advanced pake sorting dan filtering
- UI components baru (Avatar, Alert, Ribbon)
- calendar full fitur pake drag-and-drop

#### Breaking Changes

- update sidebar component API
- charting library implementation baru
- authentication system direvisi
- **Deprecations:** SimpleTable component dan legacy icon set

#### Previous Versions

baca changelog detail versi lama (1.0.0 - 1.3.0) di [documentation](https://tailadmin.com/docs/update-logs/).

## Panduan buat AI Agent

pake template ini sebagai referensi buat bikin admin dashboard. konvensi penting biar gak halu:

### Struktur Atomic Design (versi simpel)

| Level | Folder | Contoh |
|-------|--------|--------|
| Atoms | `src/partials/others/ui-elements/` | buttons, badges, avatars, alerts, inputs |
| Molecules | `src/partials/common/`, `src/partials/others/ui-elements/*/` | input groups, search bar, metric cards, dropdowns |
| Organisms | `src/partials/layout/app-layout/` | header, sidebar, theme-toggler, notification-dropdown |
| Templates | `src/pages/` | index, profile, calendar, form-elements, tables |
| Pages | `src/partials/main/*/` | dashboard widgets, page sections |

pattern: partial html di-include pake `<include src="./file.html">`. komponen reusable ada di `ui-elements/` dan `common/`.

### Clean Code

yang baik:

- semantic html (`<header>`, `<button>`, `<form>`, `<input>`)
- accessibility: `aria-label`, `aria-haspopup`, `aria-expanded`, `:aria-expanded`
- i18n siap pakai: `x-text="$t('key')"` dengan locales di `src/locales/en/common.json`
- dark mode: tailwind `dark:` classes di setiap elemen
- rtl support: `rtl:text-right`, `rtl:-scale-x-100`
- responsive: breakpoint `sm:`, `xl:`
- modular: partials per section

yang perlu diketahui:

- utility class soup: class tailwind panjang di setiap elemen
- inline alpine.js logic: `@click`, `x-data`, `x-show` langsung di html
- inline svg icons: nggak ada icon component system
- nggak ada css variables/design tokens: warna hardcoded pake tailwind classes (`bg-brand-500`, `text-gray-800`)
- `dark:` classes tiap elemen

### Convensi Cepat buat AI Agent

- Buttons: lihat `src/partials/others/ui-elements/buttons/` buat varian (default, destructive, outline, ghost, link)
- Layout: Header di `src/partials/layout/app-layout/header/`, Sidebar di `src/partials/layout/app-layout/sidebar/`
- Charts: ApexCharts lewat `src/js/components/charts/`, chart partials di `src/partials/main/dashboard/ecommerce/statistics-chart/`
- Forms: `src/partials/main/forms/form-elements/` (inputs, checkboxes, radio, select, toggle, dll)
- Tables: `src/partials/main/tables/basic-tables/`
- Auth pages: `src/partials/others/auth/sign-in/`, `src/partials/others/auth/sign-up/`
- Pages: full pages di `src/pages/` dengan subfolder `(admin-layout)` dan `(full-width-pages)`

### Tech Stack

- html + alpine.js + tailwind css v4
- webpack buat bundling
- apexcharts buat chart
- maplibre gl / leaflet buat map
- fullcalendar buat calendar

### Demo

- HTML Version: https://demo.tailadmin.com/
- Website: https://tailadmin.com

---

## License

template community edition rilis di bawah MIT License.

## Support

kalo template ini bermanfaat, bintangin repo github ini. support lo membantu kita ngembangkan dan merawat template ini.
