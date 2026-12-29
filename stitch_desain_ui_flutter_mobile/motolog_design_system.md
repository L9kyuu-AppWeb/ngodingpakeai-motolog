---
name: "MotoLog — Warm Asphalt"
description: "Sistem desain mobile-first untuk MotoLog: garasi digital lintas merek dengan estetika bengkel modern yang hangat, rapi, dan fokus pada keterbacaan angka servis serta biaya."
---

## Overview

MotoLog adalah garasi digital lintas merek untuk pemilik motor di Indonesia. Antarmukanya menggabungkan kehangatan **Warm Asphalt** dengan presisi **Crisp Mechanical**: latar belakang krem aspal hangat yang nyaman dipindai di bawah sinar matahari maupun di bengkel, dipadukan dengan oranye terakota tegas untuk aksi utama dan lencana status perawatan yang langsung terbaca dalam satu lirikan.

- **Kepribadian:** Lugas, tepercaya, rapi, dan praktis untuk penggunaan satu tangan.
- **Gaya Desain:** Tonal flat & crisp mechanical — mengandalkan garis batas tipis 1px, hierarki tipografi yang kuat, dan angka monospace tabular tanpa bayangan berat.

## Colors

Palet menggunakan **Terracotta Burnt Orange** sebagai warna primer untuk aksi utama (seperti "Catat Servis"), dipadukan dengan **Workshop Teal** sebagai aksen informasi/panduan, serta warna semantik khusus untuk status perawatan (`Jatuh Tempo`, `Segera`, `Aman`, `Belum Ada Data`).

- **Primary:** Aksi utama, tombol simpan, dan penanda navigasi aktif.
- **Accent:** Aksen panduan komponen, estimasi odometer, dan sorotan analitik.
- **Status Semantik:** Hanya digunakan untuk status jadwal perawatan dan peringatan biaya, bukan dekorasi.

```yaml
colors:
  accent: "#0F766E"
  on-accent: "#FFFFFF"
  accent-container: "#CCFBF1"
  on-accent-container: "#115E59"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#166534"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#92400E"
  light:
    primary: "#9B2F00"
    on-primary: "#FFFFFF"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#924A31"
    on-secondary: "#FFFFFF"
    secondary-container: "#FEA182"
    on-secondary-container: "#78351E"
    tertiary: "#0051AF"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF8F5"
    on-background: "#261814"
    surface: "#FAF8F5"
    surface-dim: "#EED5CD"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F0EB"
    surface-container: "#EDE6DF"
    surface-container-high: "#E6DDD4"
    surface-container-highest: "#DDD2C8"
    on-surface: "#261814"
    surface-variant: "#FFDBD0"
    on-surface-variant: "#59413A"
    outline: "#8D7168"
    outline-variant: "#DFD5CC"
    inverse-surface: "#3C2D28"
    inverse-on-surface: "#FFEDE8"
    inverse-primary: "#FFB59D"
  dark:
    primary: "#FFB59D"
    on-primary: "#5D1800"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#FFB59D"
    on-secondary: "#581E08"
    secondary-container: "#75331C"
    on-secondary-container: "#FA9E7F"
    tertiary: "#ADC6FF"
    on-tertiary: "#002E69"
    tertiary-container: "#0069DE"
    on-tertiary-container: "#ECF0FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1D100C"
    on-background: "#F7DDD6"
    surface: "#1D100C"
    surface-dim: "#1D100C"
    surface-bright: "#463631"
    surface-container-lowest: "#170B08"
    surface-container-low: "#261814"
    surface-container: "#2A1C18"
    surface-container-high: "#352722"
    surface-container-highest: "#41312C"
    on-surface: "#F7DDD6"
    surface-variant: "#59413A"
    on-surface-variant: "#E1BFB5"
    outline: "#A88A81"
    outline-variant: "#59413A"
    inverse-surface: "#F7DDD6"
    inverse-on-surface: "#3C2D28"
    inverse-primary: "#AC3400"
```

## Typography

Sistem tipografi memadukan **Plus Jakarta Sans** untuk judul yang tegas, **Instrument Sans** untuk teks UI dan panduan komponen yang jernih di layar ponsel, serta **Spline Sans Mono** untuk angka odometer, kilometer, tanggal tenggat, dan nominal Rupiah agar selalu rata kolom (`tabular-nums`).

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-lg:
    fontFamily: "Spline Sans Mono"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.3px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Menggunakan grid mobile-first **390px** dengan margin halaman `16px` dan jarak antarkartu `12px` agar nyaman dipindai dan dijangkau ibu jari. Skala spasi berbasis kelipatan `4px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Menggunakan pendekatan **Crisp Mechanical**: kartu duduk di atas permukaan `surface-container-lowest` (`#FFFFFF`) dengan batas tipis 1px `outline-variant` (`#DFD5CC`) tanpa bayangan (zero shadow). Hierarki kedalaman dibentuk melalui kontras tonal antara latar `surface` (`#FAF8F5`), kartu putih bersih, dan wadah sekunder `surface-container-low` (`#F5F0EB`).

## Shapes

Sudut membulat yang terukur dan konsisten untuk kesan mekanis yang rapi:

- **Kartu & Panel:** `12px` (`rounded-md`)
- **Input & Tombol:** `8px` (`rounded-DEFAULT`)
- **Lencana Status (`Jatuh Tempo`, `Segera`, `Aman`):** `6px` (`rounded-sm`)
- **Chip Filter & Pill Odometer:** `9999px` (`rounded-full`)

```yaml
rounded:
  xs: 4px
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Gerakan cepat, mekanis, dan fungsional tanpa animasi dekoratif yang berputar terus-menerus.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Nada bicara:** Teknis ringkas, padat, faktual, namun mudah dipahami pemilik motor awam di Indonesia.
- **Kapitalisasi:** Sentence case untuk judul dan label tombol; Title case hanya untuk nama motor dan merek.
- **Terminologi konsisten:** Gunakan "Servis" (bukan "Maintenance"), "Jatuh Tempo" / "Segera" / "Aman" / "Belum Ada Data" untuk status, "Odometer" dengan satuan `km`, dan format mata uang `Rp 125.000`.
- **Label aksi:** Selalu gunakan kata kerja spesifik ("Catat Servis", "Update KM", "Simpan Catatan", "Lihat Panduan").
- **Transparansi data:** Selalu beri label "Estimasi" jika angka odometer bukan pembacaan aktual, dan tampilkan `N/A` pada biaya/km jika jarak periode belum diketahui.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
