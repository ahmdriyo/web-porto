# Backup Data & Asset — Web Portofolio Ahmad Riyo Kusuma

Dibuat: 2026-11-27, dari commit `80ded17` (branch `update`).
Sumber: proyek `web-porto` v0.1.4 (Next.js 14.2.3 App Router, React 18, Tailwind 3, Framer Motion).
Live: https://web-porto-ahmadriyo.vercel.app/

Tujuan backup ini: memakai ulang **konten** dan **asset** di website portofolio baru
tanpa harus membongkar kode lama. Data di `data/` sudah dipisah dari komponen
(dulu tersebar di dalam file `.tsx`), jadi tinggal di-import.

## Struktur

```
backup/
├── data/              ← SEMUA konten dalam JSON (siap import)
│   ├── profile.json       nama, role, bio hero, about, kontak, EmailJS, CV, sosmed, stats, SEO
│   ├── projects.json      19 proyek (judul, kategori, deskripsi, stack, gambar, demo, github)
│   ├── experience.json    6 pengalaman kerja (deskripsi dalam HTML)
│   ├── education.json     2 riwayat pendidikan
│   ├── certificates.json  8 sertifikat
│   ├── skills.json        22 skill + nama ikon react-icons
│   ├── services.json      4 layanan/keahlian utama (section "Skills")
│   ├── navigation.json    menu navbar
│   └── theme.json         warna, font, background grid, breakpoint, tipografi
├── assets/            ← salinan persis public/ (sudah dicek identik)
│   ├── profile.png        foto profil 448×448 (juga dipakai sebagai OG image)
│   ├── icon.png           favicon/app icon 1536×1536 (3,7 MB)
│   ├── favicon.ico        favicon lama (dari app/skill/)
│   ├── project/           20 screenshot proyek
│   └── certificate/       8 gambar sertifikat
├── features/tracking/ ← fitur analytics pengunjung & klik ke Google Sheets (bisa dipasang ulang)
└── source-original/   ← salinan file sumber asli (referensi layout/animasi), BUKAN untuk di-import
```

Path gambar di JSON berbentuk `assets/project/dacapo.png`. Di proyek baru, salin isi
`assets/` ke `public/assets/` lalu pakai sebagai `"/" + item.image`
(atau ganti prefix sesuai struktur baru).

## Cara pakai di proyek baru (Next.js + TypeScript)

```ts
import projects from "@/data/projects.json";
import profile from "@/data/profile.json";

// ikon disimpan sebagai nama, render ulang lewat react-icons:
import * as Fa from "react-icons/fa";
import * as Si from "react-icons/si";
const Icon = ({ name }: { name: string }) => {
  const C = (Fa as any)[name] ?? (Si as any)[name];
  return C ? <C /> : null;
};
```

`experience.json` → field `descriptionHtml` masih berupa HTML (dengan inline style warna
`#0ed145`), sama seperti situs lama yang memakai `dangerouslySetInnerHTML`. Kalau mau
lebih rapi di situs baru, ubah ke struktur `{ summary, achievements[], technologies[] }`.

## Ringkasan analisis proyek lama

**Halaman:** single page dengan section `#home → #skills → #resume → #projects → #contact → footer`.
Resume memakai tab (Experience, Education, Certificate, Skills, About me), Projects memakai
slider Swiper, Contact mengirim form via EmailJS.

**Tema:** dark (`#1c1c22`) dengan aksen hijau neon (`#00ff99`), font JetBrains Mono,
background grid hitam 80px, foto profil bulat dengan lingkaran SVG berputar.

**Fitur backend:** tracking kunjungan & klik (Download CV + 4 sosmed) ke Google Sheets
lewat service account, dengan rate limit dan hash IP. Butuh env
`GOOGLE_SHEETS_SPREADSHEET_ID`, `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY`
(lihat `features/tracking/.env-example`; file `.env` asli **tidak** ikut di-backup).
Dependensi: `googleapis`, `zod`, `ua-parser-js`, `server-only`.
Script: `tracking:setup` dan `tracking:check` di `package.json` lama.

## Catatan data yang perlu diperiksa sebelum dipakai

Data di JSON disalin **apa adanya**; hanya nama field yang dirapikan
(`compeny` → `company`, `fieldNama/fieldValue` → `label/value`, spasi berlebih dipangkas).
Hal-hal berikut sengaja tidak diubah, sebaiknya diputuskan sendiri:

1. **Typo email** di About me: `ahmadriyo.tbn@gmial.com` (seharusnya `gmail`). Email yang benar ada di `profile.contact.email`.
2. **Lama pengalaman tidak konsisten:** Stats = `2+` tahun, hero bio = `2+ years`, About = `+ 3 Years`.
3. **Jumlah proyek:** Stats tertulis `18+`, padahal `projects.json` berisi 19.
4. **Format durasi campur bahasa:** `2025 Juni`, `2025 Des` vs `Jun`, `Dec`.
5. **Pengalaman dengan company `-`** (Rocket Deli, Transportation Management) — isi atau sembunyikan.
6. **Asset tidak terpakai:** `assets/project/company-profile.png` tidak dirujuk proyek mana pun.
7. **`icon.png` 3,7 MB** — terlalu besar untuk favicon; kompres/resize (mis. 512×512) di situs baru.
8. **Link footer rusak** di situs lama: `#skill` dan `#project` (id sebenarnya `#skills`, `#projects`).
9. **EmailJS** ID & public key ditulis langsung di kode client. Itu memang public key, tapi di situs baru lebih rapi ditaruh di env `NEXT_PUBLIC_*`.
10. Folder `public/assets/skills/` kosong, jadi tidak disalin.
