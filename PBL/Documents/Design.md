---
type: design
project: lost-found
status: active
updated: 2026-12-12
summary: Spesifikasi UI mobile dan admin dengan autentikasi Google SSO; UI v3 (figcraft) + token warna app_colors.dart, koreksi perilaku, logo baru (§2.7), dan standar animasi UI (§2.8). 2026-11-04: keputusan Opsi A push notification — lonceng tanpa badge, layar Notifikasi (§5.16) tetap empty state, toggle push (§5.19) tetap ditunda. 2026-11-29: Beranda (§5.6) memakai kapsul filter hitam full-width + grid 2 kolom kartu putih standar; Detail Barang (§5.9) memakai 4 kartu putih bersubheader seragam; PR #41 (`8f58c76`, `Ajax-261129-06` s.d. `09`, 23 commit) menambahkan sistem animasi & mikro-interaksi bawaan Flutter yang menghormati *reduced motion* (`MediaQuery.disableAnimationsOf`) di seluruh layar mobile. 2026-12-05: merge branch `feature/ui/theme-dark-light-and-buttons` (`9627a30`, `Ajax-261205-01` s.d. `06`, 17 commit) ke `develop` — Light Mode diperbarui ke abu muda netral `#F4F5F7` terverifikasi WCAG AA, Dark Mode aktif penuh via `AppPalette`, dekorasi permukaan terpusat (`AppTheme.surfaceDecoration`), tombol aksi global rounded `12 dp`, `AppLogo` memakai SVG resmi Light/Dark dengan latar & lensa Dark transparan, floating pill bottom nav transparan, serta tema `Sistem / Terang / Gelap` persisten di Pengaturan. 2026-12-09: sinkronisasi pasca-merge ke `develop` — permukaan kartu Dark Mode diperbarui ke 1A Matte (`#222226` → `#1A1A1E`, border `#34343B`, WCAG AA ≥ 5,73:1), Logo C1 (`Plus Jakarta Sans` `<path>` murni, header Beranda `144 dp`, nama brand diseragamkan `Lost&Found`) disinkronkan ke vault `PBL/Attachments/`, Beranda dibatasi 10 laporan `pending` terbaru + tombol "Lihat semua", Cari memuat laporan `pending` tanpa auto-focus dengan pagination `1, 2, 3`, metadata kartu memisahkan baris lokasi & waktu (`w600`), serta alur auto-chat klaim + tombol WhatsApp pada status `pending` & `accepted`; dan pemolesan notifikasi Android (`ic_stat_lostfound`, `#D9A800`, channel `lostfound_general`, foreground banner Light/Dark 1A Matte). 2026-12-12: sinkronisasi PR #61 (`Ajax-261212-01`) & rilis Mobile `v1.0.0` — layar Claim memakai format tanggal lokal Indonesia + dropdown ellipsis, `ChatScreen` anti-overflow keyboard pada `360×800` (composer 1–5 baris), dan `SettingsScreen` scrollable dengan tile informasi izin lokasi tanpa switch palsu.
---

# Campus Lost & Found (CLF) — Design Specification
**Untuk handoff ke Google Stitch**
Versi 2.1 · Disesuaikan dengan PRD, ERD (7 tabel), Technical Reference, dan Plan fitur terbaru · Mobile app Flutter + Dashboard admin web (Filament)

## 1. Ringkasan Proyek
CLF adalah aplikasi mobile yang membantu mahasiswa dan dosen melaporkan, mencari, dan mengembalikan barang hilang maupun ditemukan di lingkungan kampus, lengkap dengan foto dan peta interaktif untuk memilih lokasi (dengan saran gedung terdekat sebagai daftar), chat in-app antara pemilik dan penemu (penemu memverifikasi kepemilikan lewat chat), serta dashboard admin terpusat untuk menyetujui klaim.

**Tech stack:** Flutter (mobile) · Laravel + Sanctum (REST API & auth) · PostgreSQL · Filament (admin panel, terhubung ke Laravel — bukan langsung ke Flutter) · Laravel Storage untuk foto · FCM untuk push notification · Pusher (rencana migrasi ke Soketi) untuk chat real-time.

**Tim:** Anisa Aulia, Daniel Arvin Geovani, Muhammad Tsaqif Satria Firmansyah, Steven Hermawan · Dosen Pendamping: Amran Yobioktabera, S.Kom., M.Kom. · Referensi akademik: RPP PBL-202601-10 (Kelompok 4, IK-2B)

---

## 2. Design Tokens

### 2.1 Warna
Palet brand: **hitam-kuning**. Warna status (Pending/Returned/Rejected/Closed) tetap dipertahankan sebagai warna semantik terpisah dari brand, supaya tiap status laporan tetap mudah dibedakan.

| Token | Hex (Light) | Hex (Dark) | Kegunaan |
| --- | --- | --- | --- |
| `primary` | `#111111` | `#F5C400` | Aksi utama (tombol, FAB), tab aktif, tautan, ikon aktif (`onPrimary`: `#FFFFFF` Light / `#111111` Dark) |
| `primary-dark` | `#000000` | `#D9A600` | Hover/pressed state dari primary |
| `primary-soft` | `#FFF3B0` | `#3A2C05` | Background lembut ber-aksen primary (badge Claimed, chip aktif, info GPS) |
| `accent-yellow` | `#F5C400` | `#F5C400` | Aksen kuning eksplisit — border tipis, highlight, dot indikator, dekorasi |
| `success` | `#15803D` | `#4ADE80` | Status *Returned* / *Accepted*, label "Ditemukan" / "Menemukan" |
| `success-soft` | `#EAF7EE` | `#12271C` | Background badge success |
| `warning` / `label-lost` | `#A84106` | `#FB923C` | Status *Pending*, label "Hilang" / "Kehilangan" |
| `warning-soft` | `#FFF1E6` | `#2A1E11` | Background badge warning & label "Hilang" |
| `danger` | `#B91C1C` | `#F87171` | Status *Rejected*, error, aksi destruktif (Keluar, Tolak, Blokir) |
| `danger-soft` | `#FDECEC` | `#2A161A` | Background badge/alert danger |
| `neutral` | `#475467` | `#9AA3B8` | Status netral: *Closed*, *Withdrawn* |
| `neutral-soft` | `#EEF0F3` | `#232838` | Background badge neutral |
| `bg` | `#F4F5F7` | `#0A0A0A` | Background layar/canvas (Light diperbarui 2026-12-05 dari krem `#F6F1E7`; Dark aktif selaras Dashboard Admin Filament) |
| `surface` | `#FFFFFF` | `#1A1A1E` | Background kartu, input, panel (Dark 1A Matte fallback solid `#1A1A1E`, diperbarui 2026-12-09) |
| `text` | `#111111` | `#F5F5F5` | Teks utama |
| `text-secondary` | `#526071` | `#A3A3A3` | Teks sekunder, label, caption, placeholder |
| `nav-inactive` | `#526071` | `#737373` | Ikon nav nonaktif (Light sama dengan `textSecondary`) |
| `border` | `#E2E8F0` | `#34343B` | Border kartu, input, divider (Dark 1A Matte `#34343B`, diperbarui 2026-12-09) |
| `photo-placeholder` | `#E8ECF1` | `#1F1F1F` | Placeholder kotak foto di form laporan |

**Token tambahan & implementasi aktif (`lib/utils/app_colors.dart` & `lib/utils/app_theme.dart`, diperbarui 2026-12-09):**

- **Light Mode & Dark Mode via `AppPalette` (`ThemeExtension`):** Kedua tema aktif diimplementasikan di mobile (`AppTheme.lightTheme` dan `AppTheme.darkTheme`), dengan kanvas Dark Mode `#0A0A0A` (selaras Dashboard Admin Filament), `primary: #F5C400`, `onPrimary: #111111`, dan kanvas Light Mode `#F4F5F7` tetap. Seluruh pasangan teks & badge pada tabel di atas terverifikasi **WCAG AA ≥ 5,73:1** pada kedua stop permukaan Dark 1A Matte (`Ajax-261209-06`) dan **≥ 4,5:1** pada Light Mode (`Ajax-261205-02` & `05`).
- **`text-on-ink` (`#CFCABF`):** Teks di atas latar tinta/gelap (disetujui user 2026-11-01).
- **Dekorasi permukaan terpusat (`AppTheme.surfaceDecoration` / `AppSurface` / `AppSurfaceCard`):**
  - **Dark Mode (1A Matte, `Ajax-261209-06`):** gradien vertikal `#222226` → `#1A1A1E` (fallback solid `surface` `#1A1A1E`), border `1 dp` `#34343B`, dan bayangan hitam halus (`#52000000`, offset `(0, 4)`, blur radius `12 dp`).
  - **Light Mode:** warna dasar `#FFFFFF`, border `1 dp` `#E2E8F0`, dan dua bayangan ringan (hitam 5,9% offset `(0, 2)` blur `8`, serta hitam 3,9% offset `(0, 1)` blur `2`).

> [!note] Pemetaan ke kode
> Nama token di `app_colors.dart`: `bg`, `surface`, `border`, `photoPlaceholder`, `primary`, `onPrimary`, `accentYellow`, `text`, `textSecondary`, `navInactive`, `success`, `successSoft`, `warning`, `warningSoft`, `labelLost`, `danger`, `dangerSoft`, `neutral`, `neutralSoft`, `textOnInk`. Nilai lama dipertahankan sebagai alias (`background`, `textPrimary`, `textLight`, dll.) agar pemakaian lama tidak putus.

> **Aturan kontras:** di light mode `primary` hitam (`#111111`) → `onPrimary` **putih** (`#FFFFFF`). Di dark mode `primary` berganti kuning terang (`#F5C400`) → `onPrimary` **hitam** (`#111111`), supaya tetap terbaca. Label "Ditemukan"/"Menemukan" pakai `success` (hijau), label "Hilang"/"Kehilangan" pakai `warning` / `labelLost` (oranye) — bukan kuning, supaya tidak tertukar dengan badge Claimed.

### 2.2 Tipografi
Font: **Plus Jakarta Sans**.

> [!success] Status implementasi 2026-10-19 — **sudah dibundel** (E-5, PR #5, repo `lostfound-mobile`) — status dikonfirmasi user
> 4 TTF (Regular/Medium/SemiBold/Bold) dibundel di app, terdaftar di `pubspec.yaml`, dan `GoogleFonts.config.allowRuntimeFetching = false` (app gagal keras bila asset hilang, tidak lagi mengambil font saat runtime). Lokasi file: `assets/images/google_fonts/` — menyimpang dari usulan `assets/fonts` di plan; lihat open item di [[TechnicalReference]] §17. **Verifikasi uji mode pesawat di HP belum dilakukan** → E-5 berstatus *selesai di kode*, bukan selesai penuh.

| Style | Ukuran | Weight |
| --- | --- | --- |
| H1 (judul layar) | 26px | Bold |
| H2 (judul section) | 20px | SemiBold |
| H3 (judul kartu) | 16px | SemiBold |
| Body | 14px | Regular |
| Caption/Label | 12px | Medium |
| Button text | 14px | SemiBold |

### 2.3 Spacing & Radius
- Base spacing unit: 4px (gunakan kelipatan: 4, 8, 12, 16, 24, 32).
- `radius-sm`: 8px (input, button kecil)
- `radius-md`: 12px (card)
- `radius-lg`: 16px (bottom sheet, modal)
- `radius-full`: 999px (badge, chip, avatar)

### 2.4 Status Badge (mapping warna)
Nilai status disimpan **huruf kecil** di database/API; tampilan UI memakai huruf kapital di awal (mis. `pending` → "Pending").

**Status laporan (hilang & temuan):**

| Status | Warna teks | Warna background |
| --- | --- | --- |
| Pending | `warning` | `warning-soft` |
| Claimed | `primary` | `primary-soft` |
| Returned | `success` | `success-soft` |
| Closed | `neutral` | `neutral-soft` |

**Status claim:**

| Status (DB) | Label UI | Warna teks | Warna background |
| --- | --- | --- | --- |
| pending | Menunggu | `warning` | `warning-soft` |
| accepted | Diterima | `success` | `success-soft` |
| returned | Diserahkan | `success` | `success-soft` |
| rejected | Ditolak | `danger` | `danger-soft` |
| withdrawn | Dibatalkan | `neutral` | `neutral-soft` |

### 2.5 Kategori Barang
Daftar kategori **tetap** (sesuai ERD): Buku, Elektronik, Jaket/Kemeja, Dompet, Aksesoris, Alat Tulis, Lainnya. Dipakai di chip filter, dropdown form, dan filter admin.

### 2.6 Komponen & State
| Komponen | Spesifikasi |
| --- | --- |
| Button primary | bg `primary`, teks `onPrimary` (putih di Light `#FFFFFF` / hitam di Dark `#111111`), **rounded `12 dp`** (diperbarui 2026-12-05 untuk seluruh tombol aksi global termasuk `LoadingButton` & CTA), padding 12×18px, hover→`primary-dark`, disabled→abu `#D9D9D9` |
| Button outline | border 1.5px `primary`, teks `primary`, bg transparan, **rounded `12 dp`** |
| Button destructive | bg `danger`, teks putih, **rounded `12 dp`** |
| Kapsul filter, chip & badge | Tetap **pill `999 dp`**; icon button & FAB tetap lingkaran |
| Input default | border 1px `border`, bg `surface`, radius `radius-sm`, padding 10×12px |
| Input focus | border 1.5px `primary` |
| Input error | border 1.5px `danger`, teks pesan error warna `danger` 12px di bawah field |
| Disabled | Button → bg `#D9D9D9` teks putih, cursor not-allowed; input tidak bisa diketik, opacity 0.6 |
| Toggle switch (on) | bg `primary`, thumb putih |
| Toggle switch (off) | bg `#D9D9D9`, thumb putih |
| Bottom navigation | **Floating pill transparan** (`StadiumBorder`, tinggi `68 dp`, margin sisi `16 dp`, jarak `10 dp` di atas inset sistem; area luar transparan meneruskan tap & scroll; clearance `90 dp` + inset bawah sistem pada 4 tab scrollable; bersembunyi saat keyboard aktif). Light: `#FFFFFF` + border `1 dp` `#E2E8F0` + 2 bayangan melayang. Dark: `#18181B` + border `1 dp` `#2E2E2E` + bayangan melayang. |
| Bubble chat | Pesan sendiri: bg `primary`, teks kontras (lihat aturan kontras). Pesan lawan bicara: bg `surface` + border `border`, teks `text` |

### 2.7 Logo & Aset Brand

**Nama tampilan aplikasi resmi (`Ajax-261209-08`, diperbarui 2026-12-09):** diseragamkan menjadi **`Lost&Found`** pada seluruh tampilan user-facing (`MaterialApp` title, Tentang Aplikasi, Bantuan & FAQ, Profil, fallback notifikasi FCM, label Android `Lost&amp;Found`, serta `CFBundleDisplayName` / `CFBundleName` iOS).

**Varian tersedia (Logo C1, rasio `632:132`):**
- **Konstruksi Wordmark C1 (`Ajax-261209-08`):** huruf **L**, **st**, dan **Found** menggunakan outline glyph **`Plus Jakarta Sans` Bold (700)**, dan karakter **`&`** menggunakan **`Plus Jakarta Sans` SemiBold (600)** kuning **`#F5C400`**. Seluruh glyph dikonversi menjadi elemen SVG `<path>` murni (tanpa `<text>`, raster, atau referensi font eksternal) sehingga anti-fallback lintas perangkat. Kaca pembesar besar (~1,15× tinggi L, inner ring + cincin gagang emas, kilau kiri atas, pin berlubang ink, gagang 45°) menggantikan huruf "o" di "Lost", dilengkapi garis aksen modern dual-tone + diamond di bawah teks (`fill="none"` untuk menjaga opasitas di Flutter).
- **Wordmark terang (`lostfound-logo-simple.svg`):** teks hitam `#111111`, `&` kuning `#F5C400`, lensa kaca pembesar **`#FFF9E6`**, latar transparan, garis kiri opasitas 28%. Untuk Login (`AuthScreen`, maks. `326 dp` di panel putih pada tema terang), `IntroScreen`, dan header Beranda tema terang.
- **Wordmark gelap (`lostfound-logo-dark-simple.svg`):** teks putih, `&` kuning `#F5C400`, **lensa kaca pembesar & latar transparan** (`fill="none"`), garis kiri opasitas 35%, menyatu dengan kanvas `#0A0A0A` dan kartu 1A Matte `#222226` → `#1A1A1E`. Aktif dipakai di app melalui `AppLogo` berdasarkan `Brightness`.
- **Ikon persegi (`lostfound-icon.png`):** kaca pembesar + pin saja, tanpa teks, untuk launcher icon, favicon, avatar, dan Tentang Aplikasi (`72 dp`). Header Beranda merender **`AppLogo` lebar `144 dp`** (`Ajax-261209-09`, diperkecil dari `180 dp` agar proporsional dan sejajar dengan avatar).

**Aturan pakai & sinkronisasi:**
- Garis ornamen + diamond merupakan bagian dari wordmark C1; untuk ukuran ikon kecil/launcher tetap gunakan ikon persegi (`lostfound-icon.png`).
- SVG = sumber utama (`<path>` murni); PNG wordmark lama dan wordmark serif lama telah dihapus dari repo mobile, dan kedua SVG Logo C1 telah disinkronkan ke `PBL\Attachments\` agar vault dan repo memakai satu versi logo yang sama.

**Lokasi aset:** `assets/images/logo/` di repo `lostfound-mobile` dan `PBL\Attachments\` di vault Obsidian.

> [!info] UI v3 2026-11-01 — aset & font
> Logo dipakai lewat widget `app_logo.dart` (SVG via `flutter_svg`, sudah menjadi dependency). Font **Plus Jakarta Sans dibundel lokal, 4 bobot**. Sumber desain UI v3: `D:\PBL\Lost&Found.figcraft`.

### 2.8 Animasi & Mikro-Interaksi

Standar animasi aplikasi mobile Flutter diimplementasikan melalui **PR #41** (`feature/ui/home-and-detail-animations` → `origin/develop` `8f58c76`, rangkaian `Ajax-261129-06` s.d. `Ajax-261129-09`, 23 commit) sepenuhnya menggunakan **animasi bawaan Flutter tanpa dependensi eksternal baru**.

- **Aksesibilitas Gerak (*Reduced Motion*):** Seluruh animasi dan transisi halaman memeriksa `MediaQuery.disableAnimationsOf(context)` dan berubah menjadi instan (`Duration.zero` atau tampilan statis) saat pengurangan gerak sistem aktif.
- **Transisi Halaman Global (`PageTransitionsTheme`):** `AppTheme.lightTheme` menggunakan `ZoomPageTransitionsBuilder` (Android/Windows/Linux) dan `CupertinoPageTransitionsBuilder` (iOS/macOS), mengikuti preferensi *reduced motion*.
- **Staggered Entrance (`Reveal`):** Animasi masuk fade + slide vertikal berbasis `Interval` (tanpa timer eksternal) pada grid kartu Beranda (jeda maks. `220 ms`), 4 kartu section Detail Barang (`40`, `80`, `120`, `160 ms`), hasil Cari, Laporan Saya, Claim Saya, Daftar Chat/Arsip (jeda maks. `240 ms`), Form Pengajuan Claim, Detail Claim, Login (`AuthScreen`), Profil, Edit Profil, Pengaturan, serta 4 layar Info (Bantuan & FAQ, Tentang Aplikasi, Kebijakan Privasi, S&K).
- **Tactile Press Scale & Interactive Feedback:** Efek tekan `AnimatedScale` (`0.97`–`0.985`, `120 ms`) pada `FeedReportCard` (`0.97`), `ReportCard`, `_ClaimCard`, `LoadingButton` (`0.98`, disertai transisi fade/skala ke indikator loading), tombol `"Masuk dengan Google"`, search bar Beranda, `ChatReportReferenceCard`, serta tile menu Profil/Pengaturan (disertai geser chevron kanan). Pop-in diterapkan pada `EmptyState` dan badge *unread*/arsip; transisi tab bottom navigation (`200 ms`) mempertahankan `IndexedStack` dan skala ikon aktif; ruang chat menganimasikan tombol kirim, pratinjau foto draf, `QuickReplyChips`, dan indikator mengetik.
- **Sliding Pill & Skeleton Loader:** Indikator pill aktif bergeser halus (`AnimatedAlign`, `200`–`220 ms`) pada kapsul filter Beranda (`Terbaru | Hilang | Ditemukan`, `220 ms`) dan toggle jenis laporan (`Hilang | Ditemukan`) di Form Lapor; `FeedSkeletonGrid` (4 kartu kerangka pulse `900 ms`) tampil saat feed Beranda kosong dan masih memuat.
- **Hero Transitions, Galeri, & Peta:** Transisi `Hero` pada foto laporan (Beranda/Cari/Laporan Saya → Detail Barang, dibatasi agar hanya aktif dari layar pembuka yang sesuai) dan foto ruang chat (`ChatMessagePhoto` → fullscreen `InteractiveViewer` dengan guard sesi), indikator titik galeri melebar menjadi pill (`6 → 18 dp`), fade-in `Image.network` (`200 ms`), serta animasi *pin drop bounce* (`Curves.easeOutBack`), saran gedung berurutan, dan banner validasi di `LocationPickerSection`.

---

## 3. Role Pengguna
| Role | Akses |
| --- | --- |
| **User** (mahasiswa, dosen, karyawan) | Login dengan Google SSO; hanya email `@mhs.polines.ac.id`, `@dsn.polines.ac.id`, `@polines.ac.id` (domain harus cocok persis). Melaporkan barang hilang/ditemukan (foto, deskripsi, lokasi lewat pin di peta + saran gedung), mencari & memfilter laporan, mengajukan claim **langsung ke laporan target** (laporan sendiri opsional), chat dengan penemu/pemilik, menerima notifikasi. |
| **Administrator** | Dashboard web (Filament): melihat semua laporan, memverifikasi claim (terima/tolak), mencatat serah terima barang dengan foto bukti, memperbarui status, memblokir/membuka blokir pengguna, mengelola master data gedung. |

## 4. Fitur Utama
| Fitur | Perilaku UI |
| --- | --- |
| **Kamera** | Ambil foto langsung dari kamera perangkat (bukan hanya galeri). Minimal 1, maksimal 3 foto, dikompres otomatis (maks 2 MB per foto). Preview thumbnail sebelum submit, bisa dihapus/diganti. |
| **GPS & Gedung Kampus** | Lokasi dipilih lewat titik (pin) di peta (`flutter_map` + OpenStreetMap). Peta terbuka di tengah kampus tanpa pin; user menaruh pin di lokasi kehilangan/penemuan. Tombol "Lokasi saya" hanya menggeser peta ke posisi GPS, tidak menetapkan lokasi. Marker gedung dari `GET /api/buildings` tampil di peta; tap marker memilih gedung. Setelah pin ditaruh, muncul daftar saran gedung: maksimal 3 terdekat dalam radius ~75 m, urut jarak, tiap item menampilkan nama gedung dan jarak. User mengklik untuk memilih; tidak ada pilihan otomatis. Detail lokasi opsional. |
| **Claim & Verifikasi via Chat** | Claim diajukan **langsung ke laporan target** (temuan/hilang milik orang lain); laporan sendiri **opsional**. Ruang chat dengan pelapor target terbuka otomatis; pelapor memverifikasi kepemilikan lewat chat. Admin hanya menyetujui/menolak claim (admin tidak membaca isi chat). |
| **Chat In-App** | Chat real-time antara pengaju dan pelapor target, dibuka otomatis saat claim diajukan atau lewat tombol "Chat dengan Pelapor" di detail laporan. |
| **WhatsApp** | Tombol "Hubungi via WhatsApp" hanya muncul jika pelapor mengisi nomor **dan** mengizinkan nomornya ditampilkan (default: disembunyikan). **Bergantung pada plan [[Nomor WhatsApp Pengguna - Lost&Found]]** — saat ini belum ada cara user mengisi nomor. |
| **Push Notification** | Notifikasi FCM: claim diajukan, claim diproses (diterima/ditolak), barang sudah diserahkan, pesan chat baru, update pada laporan milik user. ~~Badge counter angka di ikon lonceng.~~ **2026-11-04: Opsi A diputuskan → lonceng TANPA badge angka, layar Notifikasi tetap empty state.** Tap notifikasi → deep link ke detail laporan/claim/chat. **Daftar peristiwa + keputusan ada di [[Push Notification - Lost&Found]] (keputusan 2026-11-04: Opsi A).** |

---

## 5. SPESIFIKASI LAYAR — APLIKASI MOBILE (USER)

### 5.1 Splash Screen

> [!warning] Status implementasi — logo baru
> Splash saat ini memakai latar terang + ikon persegi (asumsi, karena varian gelap belum siap). Spesifikasi splash hitam di teks lama belum berlaku; menunggu logo wordmark terang siap dan tema gelap tersedia. Lihat §2.7 Logo & Aset Brand.

**Elemen:** logo/nama "Campus Lost & Found" di tengah, background `primary` (hitam), loading indicator kecil kuning (`accent-yellow`) di bawah.

**Stitch prompt:** Buatkan splash screen mobile app, background hitam penuh `#111111`, logo teks "Campus Lost & Found" putih di tengah layar dengan subjudul kecil "CLF" warna kuning `#F5C400`, loading spinner tipis warna kuning di bagian bawah. Font Plus Jakarta Sans, sangat minimalis.

### 5.2 Onboarding (2–3 slide)
**Elemen:** ilustrasi/ikon besar per slide, judul + 1 kalimat deskripsi, dot indicator, tombol "Lewati" (kanan atas) dan "Lanjut/Mulai" (bawah, full-width hitam).
Isi slide: (1) "Lapor barang hilang atau temuan dengan cepat", (2) "Cari barangmu dan terima notifikasi saat ada kabar", (3) "Ajukan claim, verifikasi kepemilikan, dan chat langsung dengan penemu".

**Stitch prompt:** Buatkan 3 slide onboarding mobile app, tiap slide: ilustrasi line-art sederhana warna hitam dengan aksen kuning di tengah atas, judul bold 20px di bawah ilustrasi, deskripsi 14px abu-abu, dot indicator kuning untuk slide aktif, tombol "Mulai" hitam penuh di slide terakhir. Font Plus Jakarta Sans, background putih.

### 5.3 Login

> [!warning] Status implementasi — logo baru
> Logo login akan memakai wordmark terang baru (§2.7). Implementasi terkait di Ajax-261030-02.

> [!info] UI v3 2026-11-01 (GPT-261101-01)
> Login memakai logo SVG lokal (`app_logo.dart` + `assets/images/logo/`, `flutter_svg`). Latar krem `#F6F1E7`, tombol primer tinta `#111111`. Font Plus Jakarta Sans **lokal 4 bobot** (Regular/Medium/SemiBold/Bold), tidak lagi ambil dari Google Fonts runtime.

**Elemen:** logo, penjelasan singkat akun Google Polines yang didukung, tombol **"Masuk dengan Google"**. Tidak ada input password, tautan daftar, atau lupa password. Pesan error jika akun/domain tidak memenuhi syarat.

**Stitch prompt:** Buatkan layar login mobile minimalis untuk Campus Lost & Found. Logo di atas, teks "Masuk menggunakan akun Google Polines", satu tombol lebar "Masuk dengan Google" dengan ikon Google, state loading dan pesan error yang jelas. Tidak ada field email/password, tautan daftar, atau lupa password. Gaya flat, whitespace luas, palet hitam-kuning, font Plus Jakarta Sans.

### 5.4 Register — Dihapus
Dihapus karena akun user dibuat otomatis setelah Google SSO tervalidasi; tidak ada register manual. Nomor subbagian dipertahankan agar referensi historis tidak bergeser.

### 5.5 Lupa Password — Dihapus
Dihapus karena autentikasi user mobile memakai Google SSO; pemulihan akun dilakukan melalui Google. Password admin Filament dikelola terpisah.

### 5.6 Beranda (Home)

> [!warning] Status implementasi — logo baru
> Logo kecil di header Beranda akan memakai ikon persegi baru (§2.7). Implementasi terkait di Ajax-261030-02.

> [!info] UI v3 2026-11-01 (GPT-261101-01)
> **Bottom navigation 5 slot hanya ikon** — label teks dihapus; ikon nonaktif `nav-inactive` `#4A443A`, aktif tinta `#111111`. **Daftar publik hanya menampilkan laporan `pending`** — laporan yang sudah `claimed`/`returned`/`closed` tidak muncul di feed Beranda. Background krem `#F6F1E7`, kartu barang pakai label "Kehilangan" `label-lost` `#B4472F` dan "Menemukan" hijau. Chip filter **Status dihapus** (hanya jenis + kategori).

> [!info] 2026-11-04 — keputusan Opsi A (notifikasi)
> User memilih **Opsi A** di [[Push Notification - Lost&Found]]: FCM saja, tanpa tabel/endpoint notifikasi. **Ikon lonceng di header Beranda tanpa badge angka**; tap membuka layar Notifikasi (§5.16) yang tetap **empty state**. Lonceng ber-badge hanya berlaku bila Opsi B diangkat lagi nanti.

> [!info] Pembaruan 2026-11-29 (`Ajax-261129-01` PR #38 `38aedb7` & `Ajax-261129-03` PR #39 `3713d56`, `lostfound-mobile`)
> Baris filter Beranda memakai **kapsul hitam full-width** (`AppColors.primary`, `radius 999`, tinggi `44 dp`, padding halaman horizontal `24 dp`, sejajar dengan search bar dan grid kartu) berisi 3 tab sama lebar (`Terbaru`, `Hilang`, `Ditemukan`; tab aktif kuning `AppColors.accentYellow` teks hitam bold, non-aktif transparan teks putih `AppColors.onPrimary`). Daftar laporan memakai **grid 2 kolom kartu putih standar** (`FeedReportCard` non-featured, `AppColors.surface`) sejak baris pertama — kartu hitam besar (*featured card*) dihapus.

> [!info] Pembaruan 2026-12-05 (`Ajax-261205-01` s.d. `06`, `lostfound-mobile`)
> Kanvas Beranda memakai **Light `#F4F5F7` / Dark `#0A0A0A`**, sedangkan kartu feed & search bar memakai **`AppTheme.surfaceDecoration`** (border `1 dp` + gradien/bayangan halus). **Kapsul filter** di Light Mode memakai permukaan putih `#FFFFFF` + border `#E2E8F0` + tab aktif kuning `#F5C400` teks hitam (Dark: `#1A1A1E` + border `#34343B` + tab aktif kuning `#F5C400` teks hitam). Label jenis laporan memakai **`success` (`#4ADE80` Dark / `#15803D` Light)** untuk `"Ditemukan"` dan **`labelLost` (`#FB923C` Dark / `#A84106` Light)** untuk `"Hilang"`. **Bottom Navigation** kini berupa **floating pill transparan** (`StadiumBorder`, `68 dp`) di atas konten scrollable.

> [!info] Pembaruan 2026-12-09 (`Ajax-261209-03`, `04`, `06`, `07`, `08`, `09`, `lostfound-mobile`)
> - **Header & Guard:** header merender **Logo C1 `AppLogo` (`144 dp`)** sesuai tema; `HomeScreen` dan `HomeProfileAvatar` dilengkapi guard `ProviderNotFoundException` (fallback avatar `?` tanpa crash bila `AuthProvider` absen, sapaan `displayFirstName` tetap berlaku saat ada).
> - **Batas 10 Laporan Terbaru + "Lihat semua":** Beranda meminta 10 laporan `pending` per sumber dan menampilkan **maksimal 10 kartu terbaru** (untuk tab `Terbaru`, `Hilang`, maupun `Ditemukan`), diikuti tombol **"Lihat semua"** (rounded `12 dp`) di bawah grid yang berpindah ke tab **Cari** melalui `MainTabScreen` (`onOpenSearch`) tanpa menambah rute baru.
> - **Metadata Kartu Terpisah (`ReportCardMetadata`):** `FeedReportCard` (dan `ReportCard` di Cari/Laporan Saya) memisahkan baris **lokasi** di atas dan **waktu/tanggal** (`w600`) di bawah dengan jarak `4 dp` (tanpa pemisah ` · ` dan tanpa ikon lokasi agar kedua baris rata kiri; nilai kosong/null tidak dirender).

**Elemen:**
- Header: Logo C1 `AppLogo` (`144 dp`) kiri, avatar bulat kanan (`HomeProfileAvatar`, warna solid tema, berisi inisial / fallback `?`).
- Search bar singkat (tap → ke layar Cari).
- **Kapsul filter hitam full-width** (`AppColors.primary`, `radius 999`, tinggi `44 dp` dengan padding internal `4 dp` di tiap sisi dan tinggi tab `36 dp`, padding halaman horizontal `24 dp`, sejajar dengan search bar dan grid kartu) yang memuat 3 tab sama lebar (`Terbaru`, `Hilang`, `Ditemukan`, celah `4 dp`, `FittedBox.scaleDown` bila ruang menyempit): tab aktif berlatar kuning (`AppColors.accentYellow`) dengan teks hitam bold, tab non-aktif transparan dengan teks putih (`AppColors.onPrimary`, bobot 500).
- **Grid 2 kolom kartu standar** (`FeedReportCard` non-featured, maks. **10 kartu terbaru** `status=pending`) sejak baris pertama (kartu hitam besar / *featured card* di urutan pertama dihapus; tiap baris mengisi indeks `row * 2` dan `row * 2 + 1`, dan bila jumlah item ganjil, kartu terakhir tetap menempati 1 kolom kiri dan menyisakan kolom kanan), diikuti tombol **"Lihat semua"** di bawah grid untuk membuka tab Cari. Tiap kartu menampilkan foto thumbnail, nama barang, label "Kehilangan" (`label-lost`) / "Menemukan" (`success`), serta dua baris terpisah (`ReportCardMetadata`, jarak `4 dp`): lokasi (nama gedung) di atas dan waktu relatif (`timeAgo()`, bobot `w600`) di bawah.
- Pull-to-refresh, empty state ("Belum ada laporan" + tombol buat laporan).
- Bottom navigation 5 ikon: Beranda, Cari, **+ Lapor** (FAB tengah menonjol, bg hitam, ikon plus putih), Chat (badge jumlah pesan belum dibaca), Profil.

**Stitch prompt:** Buatkan home feed mobile app untuk aplikasi lost & found kampus. Header dengan avatar bulat kanan (gradasi hitam ke kuning keemasan) dan ikon bell dengan badge notifikasi. Search bar di bawah header. Baris chip filter horizontal-scroll (Semua aktif bg hitam teks putih, lainnya outline). List kartu vertikal — tiap kartu: foto kiri, nama barang, label "Kehilangan" warna oranye atau "Menemukan" warna hijau (bold, uppercase kecil), nama gedung & waktu relatif abu-abu kecil, badge status warna (oranye=Pending, kuning=Claimed, hijau=Returned). Bottom navigation 5 ikon (home, search, tombol plus mengambang di tengah berwarna hitam dengan ikon plus putih, chat bubble dengan badge kecil, user/profil), yang otomatis hilang saat scroll ke bawah dan muncul lagi saat scroll ke atas. Font Plus Jakarta Sans, palet hitam-kuning: primary hitam `#111111`, aksen kuning `#F5C400`, sangat minimalis, tanpa shadow berlebihan.

### 5.7 Cari & Filter

> [!info] Pembaruan 2026-12-09 (`Ajax-261209-04`, `05`, `07`, `lostfound-mobile`)
> - **Pemuatan Awal Aktif & Tanpa Auto-Focus:** Saat tab Cari dibuka (baik dari bottom nav maupun tombol "Lihat semua" di Beranda via `MainTabScreen`), layar **langsung memuat semua laporan aktif (`status=pending` saja, tanpa `claimed`/`returned`)** tanpa auto-focus keyboard (input menunggu fokus dari pengguna). State Cari dipertahankan saat berpindah tab (`IndexedStack`).
> - **Pagination Bernomor `1, 2, 3`:** Hasil menampilkan **10 item per halaman** dengan kontrol pagination tombol bernomor (menampilkan 3 nomor halaman dalam rentang bergerak seperti `1, 2, 3`, ditambah tombol sebelumnya & berikutnya; target sentuh ≥ `48 dp`, kontras ≥ `4,5:1` di Light & Dark Mode). Perubahan kata kunci (debounce `300 ms` dengan pembatalan respons basi) atau perubahan filter otomatis **mereset ke halaman 1**.
> - **Metadata Kartu Terpisah:** `ReportCard` (list satu kolom) memisahkan baris lokasi di atas dan tanggal lokal (`formatDate()`, `w600`) di bawah dengan jarak `4 dp` tanpa pemisah ` · `.

**Elemen:**
- Search bar (tanpa auto-focus; menunggu tap pengguna), tombol batal kanan.
- Tombol "Filter" membuka bottom-sheet: jenis (Hilang/Ditemukan), kategori (chip multi-select), **gedung** (dropdown dari master gedung), rentang tanggal, tombol "Terapkan Filter" (hitam penuh) & "Reset" (outline). **Status dihapus dari filter 2026-11-01** (UI v3) — daftar publik hanya menampilkan `pending`, jadi filter status tidak relevan.
- Hasil pencarian: list kartu satu kolom (`ReportCard`, 10 item/halaman) dengan kontrol pagination bernomor `1, 2, 3` + prev/next di bawah daftar (dengan clearance di atas floating bottom nav).
- Riwayat pencarian terakhir (chip) saat search bar kosong.
- Empty state: "Tidak ditemukan hasil untuk pencarian ini".

> [!info] UI v3 2026-11-01 — pencarian & filter
> Input krem/placeholder `photo-placeholder` `#E9E1D0`; chip terpilih tinta. Filter status dihapus (lihat di atas).

**Stitch prompt:** Buatkan layar pencarian mobile app, search bar besar di atas dengan auto-focus, di bawahnya chip "Pencarian Terakhir" (3-4 chip abu-abu), tombol filter di kanan search bar membuka bottom sheet berisi: jenis (Hilang/Ditemukan), kategori (chip multi-select, aktif bg kuning muda teks hitam), dropdown gedung, date range picker, tombol "Terapkan Filter" hitam penuh dan "Reset" outline hitam. Hasil pencarian tampil sebagai list card sama seperti home feed. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.8 Form Lapor Barang (Hilang/Ditemukan)

> [!info] Sesuai kenyataan
> Pin draggable **sudah berfungsi** (klarifikasi user 2026-10-18: "pin sudah bisa digeser, tidak ada masalah"). E-4 di [[Backlog UI Redesign - Lost&Found]] ditutup. Saran gedung (maks 3, radius ~75 m, dipilih user, tidak otomatis) juga sudah berjalan.
>
> **2026-10-19:** E-4 **dibatalkan** — pin peta berfungsi tanpa masalah selama pengujian dan perilaku tap tetap dipakai; tidak ada branch/kode. Alasan: tidak ada kerusakan yang perlu diperbaiki, sehingga item ditutup tanpa pekerjaan. Spesifikasi di bawah (tap untuk menaruh pin, pin bisa digeser, "Lokasi saya" hanya menggeser peta) **tetap berlaku** — dokumen ini bukan konflik, hanya spesifikasi yang memang sudah terpenuhi.

**Elemen:**
- Header: back + judul "Lapor Barang".
- ~~Toggle 2 opsi: "Hilang" | "Ditemukan" (aktif = bg hitam, teks putih).~~ **Sheet pemilihan Hilang/Ditemukan dihapus 2026-11-01** (UI v3) — tombol "+" di nav langsung membuka form laporan; jenis laporan dipilih di dalam form.
- Upload foto: 3 kotak 64px — kotak terisi (bg kuning muda `primary-soft`, ikon kamera hitam), kotak kosong bergaris putus-putus (placeholder `photo-placeholder` `#E9E1D0`) + ikon plus. Tombol "Ambil dari kamera" & "Pilih dari galeri". Info kecil: "Foto dikompres otomatis".
- Input Nama Barang, dropdown Kategori (7 kategori tetap), textarea Deskripsi.
- Section lokasi: peta `flutter_map` terbuka di tengah kampus tanpa pin. User menaruh pin dengan tap di peta; pin bisa digeser. Tombol "Lokasi saya" menggeser peta ke posisi GPS (tidak menetapkan pin). Marker gedung tampil di peta; tap marker memilih gedung. Setelah pin ditaruh, muncul **daftar saran gedung** (maks 3, radius 75 m, urut jarak; tiap item: nama gedung + jarak, mis. "Gedung Sekolah A · 45 m"). User klik item untuk memilih (tidak otomatis). Input "Detail Lokasi (opsional)" ("lantai 2, ruang 201"). Label section: Lost → "Lokasi Kehilangan", Found → "Lokasi Penemuan".
- Input tanggal: **Hilang** = tanggal hilang (tanggal saja); **Ditemukan** = tanggal & jam ditemukan (default: sekarang).
- Tombol "Kirim Laporan" hitam penuh, sticky di bawah.
- Validasi inline: field wajib bertanda *, pesan error merah di bawah field.

**Stitch prompt:** Buatkan form "Lapor Barang" mobile app. Di atas: toggle 2 opsi "Hilang"/"Ditemukan" (yang aktif bg hitam teks putih, yang tidak aktif outline). Bagian upload foto: 3 kotak 64px, kotak pertama sudah terisi foto (background kuning muda, ikon kamera hitam), dua kotak sisanya kosong bergaris putus-putus dengan ikon plus. Form fields: nama barang, kategori (dropdown), tanggal, deskripsi (textarea). Section lokasi: peta interaktif yang menempati sebagian layar (border gelap, rounded corners) dengan pin di tengah kampus, tombol kecil "Lokasi saya" (ikon my-location) di pojok kanan atas peta yang hanya menggeser view ke posisi GPS. Marker kecil gedung tampil di peta. Di bawah peta, daftar saran gedung vertikal — tiap item card putih dengan nama gedung dan jarak ("Gedung Sekolah A · 45 m"), item terpilih berlatar kuning muda. Input "Detail lokasi (opsional)" di bawah daftar. Tombol "Kirim laporan" hitam penuh (teks putih) menempel di bawah layar. Gaya minimalis, banyak whitespace, radius kecil 8px di semua elemen form, font Plus Jakarta Sans.

### 5.9 Detail Barang

> [!note] Implementasi 2026-10-19 (E-1, PR #6, `lostfound-mobile`)
> **Ikon share dihapus** dari header detail barang karena fungsinya belum ada — baris "ikon share" di daftar elemen bawah sudah tidak berlaku.

> [!info] Perubahan UI v3 2026-11-01 (GPT-261101-01)
> **Riwayat Status dihapus** dari layar Detail Barang. **Section kategori ditambah** (badge/chip kategori barang), **peta lokasi** dipertahankan, dan **blok "Dilaporkan oleh" diperkuat** sebagai info pelapor. Tombol "Ajukan Claim" tetap tampil untuk laporan temuan (pemilik klaim) maupun laporan hilang (penemu) selama status `pending`.

> [!info] Pembaruan 2026-11-29 (`Ajax-261129-04` PR #40 `3262906`, `lostfound-mobile`)
> Informasi di bawah judul & kode laporan dikelompokkan ke dalam **4 kartu putih** (`AppColors.surface`, `radius 20 dp`, border `AppColors.border`) dengan tipografi terpusat: seluruh subheader section memakai `13 dp` SemiBold `AppColors.textSecondary` (`#5A5347`), sedangkan nilai/isi utama memakai hitam `AppColors.text` (`#111111`). Tombol WhatsApp tidak lagi berada di layar Detail Barang karena sudah dipindahkan ke alur Detail Claim (`report_detail_whatsapp_removed_test.dart`).

**Elemen:**
- Header: back ~~+ ikon share~~ (**ikon share dihapus 2026-10-19**, lihat callout di atas).
- Galeri foto carousel (dot indicator).
- Badge status di atas judul, nama barang (H1), kode laporan kecil (mis. LST-261001-A3F9 / FND-261001-B7K2).
- **4 kartu putih** (`AppColors.surface`, `radius 20 dp`, border `AppColors.border`) dengan seluruh subheader section `13 dp` SemiBold `AppColors.textSecondary` (`#5A5347`) dan nilai/isi utama warna hitam `AppColors.text` (`#111111`):
  1. Kartu ringkasan **Kategori** (disembunyikan bila kosong) dan **Waktu Kehilangan / Waktu Ditemukan** (jam ditampilkan untuk laporan temuan, sesuai form).
  2. Kartu **Deskripsi** dengan subheader eksplisit `"Deskripsi"` dan teks isi berwarna hitam utama `AppColors.text` (`#111111`).
  3. Kartu **Lokasi Kehilangan / Lokasi Penemuan** dengan peta mini (`FlutterMap`), pill nama lokasi berwarna `AppColors.text` SemiBold, dan atribusi OpenStreetMap di bawah peta.
  4. Kartu **Dilaporkan oleh** (avatar inisial, label `"Dilaporkan oleh"`, nama pelapor `AppColors.text` SemiBold, dan badge `"Laporan Anda"` bila pemilik).
- ~~Riwayat status timeline vertikal sederhana.~~ (**dihapus 2026-11-01**, UI v3)
- Tombol "Chat dengan Pelapor" (outline, ikon chat) — selalu tersedia selama status masih aktif.
- ~~Tombol "Hubungi via WhatsApp"~~ — **dipindahkan ke alur Detail Claim** (sesuai implementasi plan [[Nomor WhatsApp Pengguna - Lost&Found]] dan tes regresi `report_detail_whatsapp_removed_test.dart`); di layar Detail Barang hanya ada tombol Chat dan CTA Klaim.
- CTA Klaim (`"Ajukan Claim"` untuk laporan temuan / `"Aku Menemukan Barang Ini"` untuk laporan hilang, hitam penuh sticky bawah) — tampil selama status `Pending`. Langsung buka form claim tanpa cek laporan sendiri. Jika sudah `Claimed`/`Returned`, tombol diganti label status non-aktif.

**Stitch prompt:** Buatkan layar detail barang mobile app. Galeri foto carousel di atas dengan dot indicator, badge status oranye "Pending" menempel di pojok foto, judul nama barang bold 20px di bawah foto dengan kode laporan kecil abu-abu, info lokasi (nama gedung) dan waktu dengan ikon pin abu-abu, section deskripsi paragraf, peta kecil dengan pin lokasi, dan riwayat status berbentuk timeline vertikal sederhana. Di bawah layar: tombol "Ajukan claim" hitam penuh (teks putih), di atasnya dua tombol outline berdampingan "Chat dengan Pelapor" dan "WhatsApp". Font Plus Jakarta Sans, palet hitam-kuning.

### 5.10 Form Pengajuan Claim

> [!note] Implementasi 2026-10-30 (Ajax-261030-03, `feature/claim/direct-claim-flow`) & Pembaruan 2026-12-09 (PR #50 / `Ajax-261209-01`)
> **Dropdown laporan sendiri kini opsional** (switch default OFF). Laporan target (temuan/hilang) ditampilkan sebagai kartu non-editable. Dua konstruktor: `.forFoundReport()` (pemilik klaim temuan) dan `.forLostReport()` (penemu klaim hilang). Switch "Tautkan laporan saya" memuat dropdown lazy (`mine=true&status=pending&per_page=50`) hanya bila ON. Kode laporan target (`code`) dipakai di kartu.
> **Auto-masuk ruang chat (PR #50 / `Ajax-261209-01`):** setelah pengajuan claim berhasil dibuat, app memanggil `createConversation` dengan ID klaim baru, mengganti layar form dengan `ClaimDetailScreen`, lalu langsung membuka `ChatScreen` (dengan guard rute aktif agar respons yang tertahan saat animasi Back tidak mengganti layar asal); menekan Back dari ruang chat kembali ke `ClaimDetailScreen`. Bila pembuatan conversation gagal, snackbar sukses tetap tampil dan `ClaimDetailScreen` tetap terbuka.

**Elemen:**
- Header back + judul "Ajukan Claim".
- Ringkasan **laporan target** (foto kecil + nama + kode, non-editable).
- Switch "Tautkan laporan saya" (default OFF) — bila ON, muncul dropdown laporan sendiri (hilang/temuan sesuai target) + tautan "Belum lapor? Buat laporan [hilang/temuan] dulu".
- Textarea "Jelaskan ciri khusus/alasan klaim".
- Tombol "Kirim Pengajuan Claim" hitam penuh.
- Catatan kecil: "Setelah diajukan, ruang chat dengan pelapor otomatis terbuka. Pelapor akan menanyakan ciri barangmu untuk memastikan ini milikmu. Admin menyetujui claim setelahnya."

**Stitch prompt:** Buatkan form pengajuan claim mobile app. Card ringkasan laporan target di atas (foto kecil kiri, nama barang dan kode kanan, abu-abu non-editable). Switch "Tautkan laporan saya" — bila aktif, muncul dropdown laporan sendiri dengan tautan kecil di bawahnya "Belum lapor? Buat laporan hilang/temuan dulu". Textarea besar "Jelaskan ciri khusus/alasan klaim". Tombol "Kirim Pengajuan Claim" hitam penuh di bawah, catatan kecil abu-abu di bawah tombol. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.11 Laporan Saya
**Elemen:** judul "Laporan Saya", tab "Semua/Aktif/Selesai", list kartu (format Beranda) dengan kode laporan dan badge status, empty state.

**Stitch prompt:** Buatkan layar "Laporan Saya" mobile app. Tab horizontal "Semua / Aktif / Selesai" di atas (tab aktif underline hitam). List kartu laporan sama seperti home feed, ditambah kode laporan kecil abu-abu di tiap kartu. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.12 Claim Saya
> [!info] Pembaruan 2026-12-12 (PR #61 `Ajax-261212-01`)
> Tampilan tanggal di layar Claim (`MyClaimsScreen`, `ClaimDetailScreen`, `ClaimScreen`) kini memakai waktu lokal perangkat dengan format lokal Indonesia (termasuk jam untuk tanggal pengajuan dan serah terima pada detail claim), serta baris detail fleksibel agar tidak overflow pada lebar `360 px` dan skala teks `200%`. Dropdown laporan di `ClaimScreen` memakai `isExpanded: true` dan ellipsis 1 baris.

**Elemen:** judul "Claim Saya", list kartu claim (foto, nama barang, tanggal pengajuan lokal Indonesia, badge status claim), tap → Detail Claim, empty state.

**Stitch prompt:** Buatkan layar "Claim Saya" mobile app, list kartu claim — tiap kartu: foto barang kiri, nama barang dan tanggal pengajuan di tengah, badge status claim (oranye=Menunggu, hijau=Diterima, merah=Ditolak, abu=Dibatalkan) di kanan. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.13 Detail Claim (User)

> [!warning] Akan berubah
> UI berubah di [[Claim Dua Arah dan Serah Terima oleh Pengguna - Lost&Found]]: tambah tombol "Barang Sudah Diserahkan" (claimant & finder) dan "Batalkan Claim" (claimant).

> [!info] Pembaruan 2026-12-09 (PR #42 `Bob-261208-01` & PR #52 `Ajax-261209-02`)
> Tombol **WhatsApp** di `ClaimDetailScreen` kini tampil pada status **`pending` dan `accepted`** apabila `counterpartWhatsapp` tersedia (setelah `trim()`, dari backend `counterpartWhatsAppFor()` yang mengecek izin opt-in & validitas nomor). Tombol tetap disembunyikan pada status **`returned`, `rejected`, dan `withdrawn`** (serta bila nomor kosong/opt-out). Data `widget.claim` awal langsung dipakai sembari reload `GET /api/claims/{id}` berjalan dengan guard `mounted` & `_claimRequestVersion`.

**Elemen:** ringkasan barang, badge status claim, tanggal pengajuan, catatan admin (tampil jika claim ditolak), tombol "Buka Chat", tombol WhatsApp (tampil pada status `pending` & `accepted` bila nomor lawan tersedia). Jika barang sudah diserahkan: section "Bukti Serah Terima" berisi foto bukti, "Diserahkan pada [tanggal, jam]", "Oleh: [nama]".

**Stitch prompt:** Buatkan layar detail claim mobile app. Atas: kartu ringkasan barang (foto kecil, nama, kode) dengan badge status hijau "Diterima". Di bawahnya info tanggal pengajuan, lalu tombol outline "Buka Chat". Di bagian bawah section "Bukti Serah Terima": foto besar berradius 12px, caption abu-abu "Diserahkan pada 30 Sep 2026, 10:30 · Oleh: Admin Kampus". Font Plus Jakarta Sans, palet hitam-kuning.

### 5.14 Daftar Chat

> [!info] Arsip & Hapus Chat — **DIIMPLEMENTASI** (2026-11-01, backend + Flutter sudah merge; fitur belum selesai penuh)
> Layar ini kini punya **tab/segmen Chat | Arsip**. Di tab Arsip tiap item menampilkan **badge "Diarsipkan"** dan aksi **Buka Arsip**. Di tab Chat: **long-press** atau **swipe kiri** pada item memunculkan menu **Arsipkan** dan **Hapus**; **Hapus** memakai **konfirmasi** dialog ("hapus untuk saya" — hanya menghilang untuk pengguna itu, bukan menghapus untuk lawan bicara). Bila chat terkait claim aktif, **Hapus diblokir** dan muncul pesan "Chat ini masih terkait claim aktif. Selesaikan atau batalkan claim terlebih dahulu sebelum menghapus chat." Aksi arsip/buka arsip/hapus lewat `PATCH .../archive`, `PATCH .../unarchive`, `DELETE .../{id}` ([[TechnicalReference]] §16). Sumber tunggal: [[Arsip dan Hapus Chat - Lost&Found]]. **Masih terbuka:** uji manual dua akun (Phase 3) dan verifikasi scheduler container (Phase 0).

**Elemen:** judul "Chat", **segmen/tab "Chat" dan "Arsip"**, list percakapan (avatar inisial, nama lawan bicara, preview pesan terakhir 1 baris, waktu, badge angka belum dibaca, nama/kode barang terkait kecil, **badge "Diarsipkan"** di tab Arsip), aksi **long-press/swipe** → menu **Arsipkan**/**Buka Arsip**/**Hapus** dengan konfirmasi, pull-to-refresh, empty state ("Belum ada percakapan").

**Stitch prompt:** Buatkan layar daftar chat mobile app. Judul "Chat" di atas. List percakapan: avatar bulat inisial (gradasi hitam ke kuning) kiri, nama lawan bicara bold, preview pesan terakhir 1 baris abu-abu, label kecil nama barang terkait, waktu di kanan atas, badge bulat kuning dengan angka untuk pesan belum dibaca. Bottom navigation dengan tab Chat aktif. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.15 Ruang Chat

> [!info] Pembaruan 2026-12-12 (PR #61 `Ajax-261212-01`)
> `ChatScreen` membatasi tinggi composer `1–5` baris dan membaca inset keyboard di atas `Scaffold` (pemberitahuan visibilitas hanya pada batas buka/tutup keyboard) agar bebas overflow pada viewport `360×800` dengan inset `300 px`. Widget `chat_report_reference.dart` membatasi judul `2` baris dan lokasi `1` baris dengan ellipsis.

> [!warning] Akan berubah
> Kartu konteks di bawah spesifikasi "kartu mini barang terkait" — usulan di [[Real-Time Chat - Lost&Found]] §Kartu Konteks di Ruang Chat (belum diputuskan). Tahap 1 read-only; tombol aksi menunggu endpoint plan [[Claim Dua Arah dan Serah Terima oleh Pengguna - Lost&Found]].

**Elemen:** header (back, avatar + nama lawan bicara), **kartu konteks barang terkait (pinned, bukan hanya kartu mini)**: foto, nama barang, kode laporan, badge status claim — tap → detail barang/claim terkait; banner tips di atas pesan untuk **penemu** pada chat terkait claim ("Tanyakan ciri yang tidak terlihat di foto dan jangan sebut ciri barangnya lebih dulu"; bisa ditutup), daftar pesan (terbaru di bawah, pemisah tanggal), input pesan + tombol kirim (kuning/hitam), indikator "mengirim…"/gagal kirim dengan opsi coba lagi.

**Stitch prompt:** Buatkan layar ruang chat mobile app. Header: tombol back, avatar inisial, nama lawan bicara, dan di bawahnya kartu konteks barang terkait yang menempel di atas daftar pesan (foto kecil + nama barang + kode laporan + badge status), bisa di-tap. Banner kecil berlatar kuning muda berisi tips verifikasi untuk penemu dengan tombol tutup. Area pesan: bubble pesan sendiri di kanan berlatar hitam teks putih, bubble lawan bicara di kiri berlatar putih dengan border tipis, waktu kecil di bawah tiap bubble, pemisah tanggal "Hari Ini". Bawah: input teks bulat dengan tombol kirim bulat berwarna kuning dan ikon hitam. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.16 Notifikasi

> [!success] 2026-12-09 — Notifikasi Android & Foreground Banner (`Ajax-261209-10` + `Bob-261209-01`, sudah merge `develop`)
> - **Ikon & Channel Android:** ikon status bar monokrom `ic_stat_lostfound` (`24×24 dp`, siluet kaca pembesar dengan pin putih `#FFFFFFFF` berlatar transparan), warna aksen `#D9A800`, channel fallback `lostfound_general` di `AndroidManifest.xml`, serta registrasi channel `Notifikasi Lost&Found` (`IMPORTANCE_HIGH`, getar, badge launcher) di `MainActivity.kt` (Android 8+).
> - **Foreground Banner (`NotificationRouter`):** memakai token `AppColors.of(context)` Light/Dark **1A Matte**, `SafeArea` (jarak atas `8 dp`, samping `16 dp`), border `1 dp`, radius `14 dp`, ikon kategori `40×40 dp` (Chat tint aksen `22%`, Claim tint primary `8%`), judul `14 sp` `w700` & isi `13 sp` maks. 2 baris, tombol tutup `48 dp`, *swipe-up dismiss*, tap membuka target setelah banner ditutup, dan timeout `4 detik` per entry (suppress chat yang sedang aktif).
> - **Bukti uji fisik pemilik:** notifikasi Android tampil dengan ikon emas `ic_stat_lostfound` dan nama `Lost&Found` (layar Notifikasi tetap empty state sesuai Opsi A).

> [!success] 2026-11-04 — implementasi MVP Opsi A selesai & diterima sementara
> Backend GPT-261104-02/04/05 (PR #24/25/27) + Flutter GPT-261104-03/06 (PR #21/22) — **sudah merge develop**. Keenam type payload (`claim_new`, `claim_accepted`, `claim_rejected`, `claim_withdrawn`, `claim_returned`, `chat`); backend `PushNotificationService` sinkron best-effort; Flutter `FcmService` lifecycle guard per sesi, keenam type handled, foreground banner ~4s suppress chat aktif, logout PUT+conditional DELETE. Uji manual 2 HP **"sebagian besar berhasil"**, rincian skenario belum lengkap. **Layar Notifikasi tetap empty state** (sesuai Opsi A); **ikon lonceng di header Beranda tanpa badge angka**. Opsi B (tabel history + badge) ditunda, bukan dibatalkan.

> [!info] Keputusan Opsi A (2026-11-04)
> User memilih **Opsi A** di [[Push Notification - Lost&Found]]: FCM saja, tanpa tabel/endpoint notifikasi. Karena itu **layar ini tetap empty state** (tanpa daftar berisi, tanpa riwayat, tanpa badge angka); daftar jenis di bawah **tidak diimplementasi** selama Opsi A. Layar berubah hanya bila **Opsi B diangkat lagi** (butuh update [[ERD]]/`schema.dbml`/[[PRD]]).

> [!warning] Implementasi lama (dikoreksi 2026-11-04)
> Apakah layar ini berisi daftar notifikasi (dengan riwayat + badge angka) atau hanya empty state **bergantung keputusan Opsi A/B** di [[Push Notification - Lost&Found]] — opsi A (FCM saja, tanpa tabel) berarti layar ini disembunyikan/di-empty-state dan ikon lonceng tanpa badge. **2026-11-04: Opsi A diputuskan & diimplementasi** (lihat callout di atas).
>
> Status implementasi (2026-10-18, sudah digantikan): layar ini **belum dikerjakan** dan masuk daftar prasyarat **F-4** di [[Backlog UI Redesign - Lost&Found]] (butuh keputusan Opsi A/B lebih dulu). Ikon lonceng di header Beranda saat ini belum punya sumber data notifikasi. **→ 2026-11-04:** ikon lonceng tanpa badge, layar empty state, keputusan Opsi A diterima sementara.

**Elemen:** judul "Notifikasi" + "Tandai semua dibaca", list notifikasi (ikon jenis, judul, deskripsi 1 baris, waktu relatif, titik kuning jika belum dibaca), grouping "Hari Ini/Kemarin/Lebih Awal", empty state. Jenis: claim baru, claim diterima/ditolak, barang diserahkan, pesan chat baru, update laporan. Diakses lewat ikon lonceng di header Beranda.

**Stitch prompt:** Buatkan layar notifikasi mobile app, header dengan tombol back, judul "Notifikasi" dan tombol kecil "Tandai semua dibaca" di kanan. List notifikasi dikelompokkan dengan label section "Hari Ini" dan "Kemarin". Tiap item: ikon bulat kecil (bg kuning muda, ikon hitam) kiri, judul bold 14px dan deskripsi 1 baris abu-abu, waktu relatif kanan atas, dot kuning kecil di kiri item yang belum dibaca. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.17 Profil
**Elemen:** avatar besar + nama + email Google + NIM (bila tersedia), tombol "Edit Profil", menu list (Laporan Saya, Claim Saya, Pengaturan, Bantuan/FAQ, Tentang Aplikasi), tombol "Keluar" (merah) di paling bawah.

**Stitch prompt:** Buatkan layar profil mobile app. Avatar bulat besar di tengah atas (background gradasi hitam ke kuning, inisial putih), nama lengkap bold di bawahnya, email abu-abu kecil, NIM hanya jika tersedia. Tombol outline "Edit Profil" di bawah. List menu vertikal dengan ikon kiri, label tengah, chevron kanan untuk tiap item (Laporan Saya, Claim Saya, Pengaturan, Bantuan, Tentang Aplikasi). Tombol "Keluar" teks merah di paling bawah tanpa background. Bottom navigation dengan tab Profil aktif. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.18 Edit Profil

> [!warning] Akan berubah
> Field "No. WhatsApp" belum punya jalur penyimpanan di backend — spesifikasinya bergantung pada plan [[Nomor WhatsApp Pengguna - Lost&Found]] (usul `PUT /users/me` untuk field `whatsapp`; nama & email tetap read-only karena Google SSO).
>
> Status implementasi (2026-10-18): **belum pasti.** Klarifikasi user: WhatsApp "sepertinya belum masuk implementasi / masih plan", tetapi ada laporan toggle "Tampilkan nomor WhatsApp ke pengguna lain" menampilkan **nilai stale** — dicatat sebagai **E-1 (tinggi)** di [[Backlog UI Redesign - Lost&Found]] dan masuk daftar "perlu verifikasi kode". Perbaikan apa pun tidak boleh menambah dependensi ke plan Nomor WhatsApp (endpoint pengisian nomor tetap belum ada).
>
> **Pembaruan 2026-10-19 (E-1, PR #6):** toggle/field WhatsApp **ada** di app dan nilai stale **sudah diperbaiki** — `User.copyWith` + `ApiClient.saveCachedUser` (penyebab: cache user hanya ditulis saat `googleLogin`). Test `wa_visibility_persist_test.dart`. Yang **tetap belum ada** adalah jalur pengisian nomor di backend ([[Nomor WhatsApp Pengguna - Lost&Found]]).

**Elemen:** back + judul, avatar dengan tombol ubah foto, input Nama Lengkap, NIM hanya-baca (sembunyikan bila kosong), No. WhatsApp (bisa diisi; format `62...`, normalisasi otomatis, boleh dikosongkan), toggle "Tampilkan nomor WhatsApp ke pengguna lain" (**default mati; aktif hanya bila nomor terisi**; bila nomor kosong toggle non-aktif dan nilainya dipaksa mati, dengan keterangan privasi), Email (hanya-baca, terikat Google SSO), tombol "Simpan Perubahan" hitam penuh.

**Stitch prompt:** Buatkan layar edit profil mobile app, avatar bulat di atas dengan ikon kamera kecil overlay di pojok kanan bawah avatar (bg kuning, ikon hitam) untuk ganti foto, field Nama Lengkap/NIM hanya-baca (sembunyikan bila kosong)/No. WhatsApp tersusun vertikal, di bawahnya toggle switch hitam "Tampilkan nomor WhatsApp ke pengguna lain" dengan teks bantuan abu-abu, field Email (hanya-baca, terikat Google SSO) berstatus disabled (abu-abu), tombol "Simpan Perubahan" hitam penuh di bawah. Font Plus Jakarta Sans, palet hitam-kuning.

### 5.19 Pengaturan (Settings)

> [!warning] Akan berubah
> Status implementasi (2026-10-18), perbaikan terkait di [[Backlog UI Redesign - Lost&Found]]:
> - **Toggle "Notifikasi push" disembunyikan** sampai push benar-benar bisa dimatikan (**E-1**, tinggi) — lihat [[Push Notification - Lost&Found]]. **2026-11-04: keputusan Opsi A tidak mengubah ini — toggle push tetap DITUNDA** (belum diputuskan eksplisit oleh user). Catatan: push **belum pernah diuji langsung** di HP (klarifikasi user 2026-10-18).
> - Toggle "Tampilkan nomor WhatsApp" dilaporkan **nilai stale** (**E-1**), tetapi keberadaannya di app belum diverifikasi (user: WA belum masuk implementasi). Posisinya (tetap di sini atau hanya di Edit Profil §5.18) masih **belum diputuskan** ([[Nomor WhatsApp Pengguna - Lost&Found]]). **2026-10-19:** toggle **terbukti ada** dan nilai stale sudah diperbaiki (PR #6). Posisi toggle **masih** belum diputuskan.
> - **Versi aplikasi** masih hardcode `1.0.0`; usul memakai `package_info_plus` **menunggu persetujuan user** (dependensi baru).
> - **Kebijakan privasi & Syarat & ketentuan** masih teks hasil agent — **wajib review manusia** sebelum dipakai.
> - ~~Bundel font Plus Jakarta Sans (§2.2) belum diterapkan di app — **E-5**, sedang.~~ **Sudah diterapkan 2026-10-19** (PR #5).

> [!info] Pembaruan implementasi 2026-10-19 (E-1 & E-5, PR #5 & #6, `lostfound-mobile`)
> - **Bundel font sudah diterapkan** — E-5 selesai di kode (lihat §2.2). Baris "belum diterapkan" di atas sudah tidak berlaku.
> - **Toggle push sudah disembunyikan** — flag `_showPushToggle = false` (bertanda `TODO(ui-gap)`, dipulihkan saat FCM bisa unsubscribe). Jadi grup "Notifikasi & Privasi" saat ini **tidak menampilkan** toggle notifikasi push.
> - **Toggle WhatsApp kini persisten** — nilai tidak stale lagi (`User.copyWith` + `ApiClient.saveCachedUser`); penyebab lama: cache user hanya ditulis saat `googleLogin`. Endpoint pengisian nomor tetap belum ada ([[Nomor WhatsApp Pengguna - Lost&Found]]).
> - **Teks "Tema gelap belum tersedia." dihapus.** Pilihan tema gelap masih belum tersedia.

> [!info] Pembaruan implementasi 2026-12-05 (`Ajax-261205-01`, `lostfound-mobile`)
> - **Pilihan Tema Aplikasi (`Sistem / Terang / Gelap`) kini sudah diimplementasikan & persisten** melalui `ThemeController` + `SharedPreferences` (`app_theme_mode`, default `ThemeMode.system`), dibaca sebelum render pertama aplikasi.

> [!info] Pembaruan implementasi 2026-12-12 (PR #61 `Ajax-261212-01`, `lostfound-mobile`)
> - **Scrollable & skala teks 200%:** konten `SettingsScreen` kini dapat digulir (teruji pada `360×800` dan `800×360` dengan skala teks `200%`) sehingga seluruh opsi termasuk versi aplikasi tetap terjangkau.
> - **Izin lokasi tanpa switch palsu:** switch lokasi diganti dengan tile informasi/petunjuk untuk mengelola izin lokasi lewat pengaturan perangkat (mengikuti batas akses plugin lokasi di [[TechnicalReference]] §9 yang hanya lewat tombol "Lokasi saya").

**Elemen:**
- Grup "Tampilan": Tema aplikasi (Sistem/Terang/Gelap).
- Grup "Notifikasi & Privasi": Notifikasi push (toggle — **ditunda** sampai push benar-benar bisa dimatikan, lihat [[Push Notification - Lost&Found]]), Izin lokasi (tile informasi/petunjuk pengaturan perangkat, tanpa switch), Tampilkan nomor WhatsApp (toggle, default mati; statusnya perlu diputuskan apakah tetap di sini atau hanya di Edit Profil — lihat [[Nomor WhatsApp Pengguna - Lost&Found]]).
- Grup "Lainnya": Kebijakan privasi, Syarat & ketentuan, Versi aplikasi.

**Stitch prompt:** Buatkan layar pengaturan mobile app dengan grup-grup section: grup "Tampilan" (tema aplikasi dengan value+chevron kanan), grup "Notifikasi & privasi" (notifikasi push, izin lokasi, tampilkan nomor WhatsApp — masing-masing dengan toggle switch hitam), grup "Lainnya" (kebijakan privasi, syarat & ketentuan, versi aplikasi). Tiap grup berupa card putih dengan radius 12px di atas background abu muda. Font Plus Jakarta Sans, palet hitam-kuning.

---

## 6. SPESIFIKASI LAYAR — DASHBOARD ADMIN (WEB)
> Dashboard dibangun dengan **Filament**. Desain di bawah dipakai sebagai referensi tampilan dan tema (warna `primary` hitam/kuning, font Plus Jakarta Sans), bukan sebagai aplikasi web terpisah.

### 6.1 Login Admin

> [!info] Status implementasi — logo baru
> Logo baru (§2.7) BELUM diterapkan di sisi backend/Filament. Usulan penerapan di login admin dan landing page admin = usulan terpisah, butuh persetujuan user.

**Elemen:** card login di tengah layar (background hitam gradasi di sekelilingnya), logo, input Email & Password, tombol "Masuk sebagai Admin" hitam penuh.

**Stitch prompt:** Buatkan layar login admin web, background penuh hitam `#111111` dengan aksen bentuk geometris kuning tipis di sudut, card login putih di tengah (radius 16px, shadow lembut) berisi logo, field email, field password, tombol "Masuk sebagai Admin" hitam penuh. Font Plus Jakarta Sans.

### 6.2 Dashboard (Ringkasan)
**Elemen:**
- Sidebar kiri: menu (Dashboard, Laporan Hilang, Laporan Temuan, Claim, Pengguna, grup "Master Data" → Gedung), item aktif bg kuning muda + teks hitam bold.
- Topbar: judul halaman + avatar admin kanan.
- Grid 4 kartu statistik: Total Laporan Hari Ini, Laporan Pending, Claim Menunggu Verifikasi, Barang Telah Dikembalikan.
- Grafik tren laporan 7 hari terakhir (line/bar chart, warna hitam/kuning).
- Tabel "Laporan Terbaru" (5 baris) + tabel "Claim Menunggu" + link "Lihat semua".

**Stitch prompt:** Buatkan dashboard admin web untuk aplikasi lost & found kampus. Sidebar kiri gelap (hitam `#111111`) dengan menu Dashboard/Laporan Hilang/Laporan Temuan/Claim/Pengguna dan grup "Master Data" berisi Gedung, item aktif berbentuk pill background kuning `#F5C400` teks hitam. Area konten: topbar dengan judul "Dashboard" dan avatar admin kanan, grid 4 kartu statistik (angka besar + label), grafik bar/line tren 7 hari warna hitam dengan aksen kuning, tabel "Laporan Terbaru" dan tabel "Claim Menunggu" di bawahnya dengan kolom foto/nama/status/tanggal. Gaya bersih, flat, border tipis, tanpa shadow berat, palet hitam-kuning: primary hitam `#111111`, aksen kuning `#F5C400`, font Plus Jakarta Sans.

### 6.3 Daftar Laporan (Hilang & Temuan)
**Elemen:** tab "Hilang | Temuan"; search bar + filter (status, kategori, gedung, tanggal) di atas tabel; tabel kolom Foto/Kode/Nama Barang/Kategori/Gedung/Status (badge)/Pelapor/Tanggal/Aksi; aksi: Lihat Detail, Ubah Status, Hapus; pagination.

**Stitch prompt:** Buatkan halaman "Daftar Laporan" admin web, sidebar sama seperti dashboard, konten: tab "Hilang | Temuan" di atas, search bar dan filter dropdown (status, kategori, gedung, tanggal), tabel dengan kolom thumbnail foto, kode laporan, nama barang, kategori, gedung, badge status warna, nama pelapor, tanggal, dan kolom aksi berisi ikon mata (detail), ikon edit status, ikon hapus. Pagination di bawah tabel. Font Plus Jakarta Sans, palet hitam-kuning.

### 6.4 Detail Laporan (Admin)
**Elemen:** galeri foto, data lengkap (kode, nama, kategori, deskripsi, gedung + detail lokasi + peta, tanggal, data pelapor), badge status, tombol aksi: Ubah Status (dropdown), Hapus.

**Stitch prompt:** Buatkan halaman detail laporan admin web, dua kolom: kiri galeri foto besar, kanan data laporan (kode, nama barang, kategori, deskripsi, data pelapor, gedung dan peta kecil lokasi) dan badge status di atas. Di bawah, panel aksi dengan dropdown "Ubah Status" dan tombol teks "Hapus Laporan" warna merah. Font Plus Jakarta Sans, palet hitam-kuning.

### 6.5 Daftar Claim

> [!warning] Akan berubah
> Tabel berubah di [[Claim Dua Arah dan Serah Terima oleh Pengguna - Lost&Found]]: tambah kolom accepted_at, closed_reason, filter claim kedaluwarsa.
>
> **Revisi 2026-10-19 (disetujui, belum diimplementasi):** claim tidak lagi wajib punya laporan sendiri — kolom laporan asal pengklaim bisa NULL. Detail claim harus tahan sisi laporan kosong.

**Elemen:** search + filter status claim; tabel kolom Foto Barang/Nama Barang/Nama Pengklaim/Tanggal Pengajuan/Status/Aksi (Lihat Detail, Terima, Tolak).

**Stitch prompt:** Buatkan halaman "Daftar Claim" admin web, tabel dengan kolom foto barang, nama barang, nama pengklaim, tanggal pengajuan, badge status (oranye=Menunggu, hijau=Diterima, merah=Ditolak), dan kolom aksi dengan tombol kecil "Terima" (hitam) dan "Tolak" (outline merah). Search bar dan filter status di atas tabel. Font Plus Jakarta Sans, palet hitam-kuning.

### 6.6 Detail Claim (Admin)

> [!warning] Akan berubah
> Aksi berubah di [[Claim Dua Arah dan Serah Terima oleh Pengguna - Lost&Found]]: tombol Terima jadi override (bukan jalur utama), tambah aksi Cabut Claim.
>
> **Revisi 2026-10-19 (disetujui, belum diimplementasi):** panel kiri/kanan (laporan hilang & temuan) boleh kosong bila pengaju tidak menautkan laporan sendiri; tampilkan "—" atau "Tidak ditautkan".

**Elemen:** dua panel berdampingan untuk perbandingan: kiri = laporan temuan (foto, deskripsi, gedung, tanggal, penemu); kanan = laporan hilang milik pengklaim (foto, deskripsi, gedung, tanggal) + data pengklaim (nama, email, NIM) dan alasan claim. Tombol: Terima Claim (hijau), Tolak Claim (merah, wajib catatan admin). Setelah claim diterima: tombol "Serahkan Barang" dengan upload foto bukti serah terima; setelah selesai tampil foto bukti, waktu serah terima, dan nama petugas. Admin tidak melihat isi chat.

**Stitch prompt:** Buatkan halaman detail claim admin web. Dua panel berdampingan: kiri "Laporan Temuan" (foto, deskripsi, gedung, tanggal, nama penemu), kanan "Laporan Hilang Pengklaim" (foto, deskripsi, gedung, tanggal) dengan di bawahnya data pengklaim (nama, email, NIM) dan alasan claim. Di bawah, tombol "Terima Claim" hijau penuh dan "Tolak Claim" outline merah (membuka field catatan admin wajib diisi). Tambahkan panel "Serah Terima" dengan area upload foto bukti dan tombol "Serahkan Barang". Font Plus Jakarta Sans, palet hitam-kuning, layout dua kolom agar admin mudah membandingkan kedua laporan.

### 6.7 Kelola Pengguna
**Elemen:** search + filter status akun; tabel kolom Nama/NIM/Email/Jumlah Laporan/Status Akun (Aktif/Diblokir)/Aksi (Blokir dengan alasan / Buka Blokir, Lihat Detail Aktivitas).

**Stitch prompt:** Buatkan halaman "Kelola Pengguna" admin web, tabel dengan kolom nama, NIM, email, jumlah laporan, badge status akun (hijau=Aktif, merah=Diblokir), dan tombol aksi "Blokir"/"Buka Blokir" serta ikon "Lihat Detail". Tombol "Blokir" membuka dialog dengan textarea alasan. Search bar dan filter status di atas tabel. Font Plus Jakarta Sans, palet hitam-kuning.

### 6.8 Master Gedung
**Elemen:** tabel gedung (Nama, Kode, Tipe [gedung/lab/bengkel/parkiran/fasilitas], Latitude, Longitude), search nama/kode, filter tipe, tombol "Tambah Gedung", ikon edit/hapus per baris; form tambah/edit: nama, kode, tipe, latitude, longitude, deskripsi, tombol "Simpan".

**Stitch prompt:** Buatkan halaman "Master Gedung" admin web, sidebar sama seperti dashboard dengan item Gedung aktif. Konten: search bar, filter dropdown tipe (Gedung/Lab/Bengkel/Parkiran/Fasilitas), tombol hitam "Tambah Gedung" di kanan atas, tabel dengan kolom nama, kode, badge tipe, latitude, longitude, dan ikon edit/hapus. Form tambah gedung tampil sebagai modal dengan field nama, kode, tipe (dropdown), latitude, longitude, deskripsi, dan tombol "Simpan" hitam penuh. Font Plus Jakarta Sans, palet hitam-kuning.

---

## 7. Referensi Modul (dari RPP)
1. Pengembangan Modul Login & Home
2. Pengembangan Modul Home
3. Pengembangan Modul Upload Foto, GPS, dan Claim
4. Laporan Hilang / Laporan Temuan
5. Pencarian & Filter
6. Sistem Claim
7. GPS
8. Kamera
9. Push Notifications (FCM)
10. Dashboard Admin

## 8. Catatan Teknis
- Frontend mobile: Flutter
- Backend: Laravel (REST API) + Laravel Sanctum
- Database: PostgreSQL (7 tabel: users, buildings, lost_reports, found_reports, claims, conversations, messages)
- Admin panel: Filament (terhubung ke Laravel, bukan langsung ke Flutter)
- Penyimpanan foto: Laravel Storage (disk public)
- Push notification: FCM (`firebase_messaging` + `kreait/laravel-firebase`)
- Chat real-time: Pusher (MVP) → Soketi
- Repository: Gitea kampus (Private): `git.informatikapolines.id/Daniel_Geovani/lostfound-backend` dan `lostfound-mobile` (HTTPS). Issue/Milestone Gitea: digunakan. Monitoring: belum ditentukan.

---
*Dokumen ini siap dipakai sebagai brief untuk generate di Google Stitch. Generate satu layar (atau beberapa layar sejenis) per prompt, pakai teks "Stitch prompt" di tiap section secara langsung, supaya hasilnya tidak terpotong dan konsisten antar layar.*
