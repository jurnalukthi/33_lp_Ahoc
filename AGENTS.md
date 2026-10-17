# AGENTS.md

## Batasan Ruang Kerja (Workspace Boundary)
- **ATURAN MUTLAK**: Dilarang keras memodifikasi, menambah, atau menghapus file apa pun yang berada di luar root folder proyek ini (`/mnt/DATASOURCES/My Projects/Projects2026/33_lp_Ahoc`).
- Semua operasi baca, tulis, edit, dan eksekusi skrip wajib dibatasi hanya di dalam repositori ini.

## Ringkasan Proyek
Landing page penjualan ebook *300 Soal Jawab Hukum Pidana Korupsi 2026: Referensi Mahasiswa, Advokat & Calon Hakim Ad Hoc*.

## Tech Stack
- **Framework**: Next.js 15 (App Router, Static Export)
- **Styling**: Tailwind CSS v4, shadcn/ui
- **Typography**: EB Garamond (Heading), Lato (Body)
- **Palette**: Navy Blue (`#1E3A8A`), Gold (`#B45309`), Background (`#F8FAFC`)

## Perintah Kerja (Workdir: `lp-ebook/`)
```bash
npm run dev      # Server pengembangan lokal
npm run build    # Static build ke out/
npm run lint     # Linting kode
```

## Struktur Direktori
- `lp-ebook/`: Aplikasi utama Next.js.
  - `app/`: Routing, layout, metadata SEO, `globals.css`.
  - `components/`: Komponen UI shadcn dan section landing page.
  - `data/`: Data konten statis (`chapters.ts`, `faq.ts`, `pricing.ts`, `features.ts`).
- `design-system/`: Dokumentasi sistem desain UI/UX.
- `.github/workflows/`: Konfigurasi CI/CD deploy ke GitHub Pages.

## Pedoman Penulisan (Copy & Tone)
- Bahasa Indonesia formal, akademis, lugas.
- Hindari kata klise/dramatis: ganti *nyaris* -> *hampir*, *sangat krusial* -> *bernilai penting*, *mubazir* -> *berlebihan*.
- Prioritaskan fakta hukum KUHP Nasional (UU No. 1/2023) dan kejelasan materi.

## Strategi Promosi Media Sosial

### Referensi & Aset Konten
- **Caption & Copywriting:** `campaign_reels/output/CAPTIONS_DAN_COPYWRITING.md`
- **Video Reels:** `campaign_reels/output/reels_1_transisi_kuhp.mp4`, `reels_2_persiapan_ujian.mp4`
- **Carousel Slides:** `campaign_reels/output/carousel_post/` (5 slide feed Instagram)
- **Strategi Lengkap:** `marketing-assets/ig-campaign-strategy/` (14-hari posting schedule, caption siap pakai, engagement tactics)
- **Aset Visual:** `marketing-assets/` (cover mockup, carousel IG, Meta ads banner, story vertikal)

### Alur Posting (Urutan Prioritas)
1. **Reels 1** (Instagram/TikTok): "Transisi KUHP 2026 & Ancaman Delik Korupsi" → Caption di `CAPTIONS_DAN_COPYWRITING.md`
2. **Reels 2** (LinkedIn/Instagram): "Persiapan Seleksi Hakim Ad Hoc & UPA" → Caption siap pakai
3. **Carousel Feed** (Instagram): "5 Perubahan Kunci Pasca KUHP Nasional 2026" → Slide images ready
4. **Meta Ads Banner** (Facebook/Instagram Ads): 1200x628px → Gunakan slide-1.png dan slide-5.png untuk A/B test
5. **Instagram Story Vertikal** (Story): 1080x1920px → Daily story blitz, urgency countdown, testimonial

### Blocking Task (Wajib Sebelum Publikasi)
⚠️ **UPDATE LYNK URL** di `lp-ebook/data/pricing.ts`:
```typescript
export const pricing = {
  online: {
    ctaUrl: "https://lynk.id/jurnalukhti/[ID_ONLINE]",  // Ganti dengan URL Lynk asli
  },
  pdf: {
    ctaUrl: "https://lynk.id/jurnalukhti/[ID_PDF]",  // Ganti dengan URL Lynk asli
  }
}
```
Setelah URL update, rebuild landing page: `npm run build` di `lp-ebook/`.

### Direktori Penting (Media & Strategy)
- `marketing-assets/`: Semua aset visual (gambar, prompts, strategy docs)
- `marketing-assets/ig-campaign-strategy/`: Timing posting, caption final, engagement plan
- `marketing-assets/02-carousel-instagram/`: 5 slide ready (slide-1.png s.d. slide-5.png)
- `marketing-assets/03-meta-ads-banner/`: Banner 1200x628px
- `marketing-assets/04-story-vertical/`: Story 1080x1920px
- `campaign_reels/output/`: Video reels + captions siap pakai

### Copy Guidelines untuk Medsos
- **Tone**: Akademis, otoritatif, profesional (dark academia aesthetic)
- **Format Caption**: Hook (emosi/problem) → Rule (solusi hukum) → CTA (link bio/Lynk)
- **Hashtag**: 20-25 per post untuk jangkauan maksimal
- **Posting Time**: Senin-Jumat 07:00-09:00, 12:00-13:00, 19:00-21:00 WIB (optimal legal audience)
- **Hindari**: Dramatis, klise, berlebihan. Fokus fakta KUHP 2026.

## Status Eksekusi Promosi (Updated: 2026-10-05)

### ✅ Siap Eksekusi
- **URL Lynk Online (Baca Online):** `https://lynk.id/jurnalukhti/gy6gl1l7lwx4` (Rp 45.000)
- **URL Lynk PDF (Full Download):** `https://lynk.id/jurnalukhti/3o7z58k79wpv` (Rp 145.000)
- **Landing Page:** Sudah deployed (static build selesai)
- **Video Reels:** `reels_1_transisi_kuhp.mp4`, `reels_2_persiapan_ujian.mp4` ready
- **Carousel IG:** 5 slide ready (slide-1.png s.d. slide-5.png)
- **Meta Ads Banner:** 1200x628px ready
- **Instagram Story Vertikal:** 1080x1920px ready
- **Caption & Copy:** Semua siap di `CAPTIONS_DAN_COPYWRITING.md` dan `ig-campaign-strategy/`

### 🔄 Posting Queue (Urutan)
1. **Reels 1** - Transisi KUHP 2026 & Ancaman Delik Korupsi
2. **Reels 2** - Persiapan Seleksi Hakim Ad Hoc & UPA
3. **Carousel Feed** - 5 Perubahan Kunci KUHP Nasional 2026
4. **Meta Ads Campaign** - A/B test banner di Facebook/Instagram
5. **Story Daily Blitz** - Countdown, testimoni, urgency (14 hari)

### 📊 Tracking
- Lihat detail di `PROMO_STATUS.md` (tracking posting real-time)
