# dashboard-design

Skill untuk Claude yang membantu membuat, merombak, dan mengkritik UI dashboard supaya terlihat dirancang dengan sengaja, bukan hasil template AI.

## Masalah yang diselesaikan

Dashboard buatan AI biasanya mirip semua: empat kartu statistik sama besar di atas, grafik area dengan gradien dan glow, donut tiga irisan, sidebar "Dashboard / Analytics / Reports / Settings", data contoh "John Doe" dan angka bulat, plus sapaan "Welcome back 👋". Rapi, tapi tidak membantu orang mengambil keputusan.

Skill ini mengubah cara Claude bekerja:

1. **Mulai dari pengguna dan keputusan**, bukan dari komponen: siapa yang buka, pertanyaan utamanya apa, setelah itu dia ngapain.
2. **Direction dari produknya**: karakter, dunia, momen, dan satu detail khas (signature), lalu dicek ke daftar anti-slop sebelum menulis kode.
3. **Chrome tenang, satu atau dua momen kaya**: kartu pembayaran, folder, ilustrasi, grafik yang digambar dengan teliti. Sisanya netral.
4. **Bentuk mengikuti data**: ring, dot grid, ticker, baris berperingkat, bukan satu bentuk kartu untuk semua.
5. **Angka selalu punya pembanding dan periode**, grafik dipilih dari pertanyaan.
6. **Data contoh yang masuk akal** untuk domainnya, termasuk yang jelek.
7. **State lengkap**: loading, kosong, error, data basi, tanpa akses.
8. **Redesign berurutan**: audit, lalu 9 tahap (spasi, warna, ikon, copy, tipe, layout, detail, momen, motion).
9. **9 gambar referensi** di dalam skill, dengan catatan apa yang diambil dan apa yang ditinggalkan.

## Isi repo

```
dashboard-design-skill/
├── README.md
├── LICENSE                      # CC BY 4.0
├── NOTICE.md                    # atribusi unslop dan catatan gambar referensi
├── examples/
│   └── prompts.md               # prompt untuk mengetes skill
└── dashboard-design/            # <- folder skill-nya
    ├── SKILL.md                 # instruksi utama
    ├── references/
    │   ├── refs.md              # catatan 9 gambar referensi
    │   ├── refs/*.webp          # gambar referensi
    │   ├── anti-slop.md         # katalog tanda "buatan AI" dan alternatifnya
    │   ├── tokens.md            # spasi, ramp netral, aksen, tipe, radius, motion
    │   ├── moments-and-objects.md # momen, objek dari kode, bentuk mengikuti data
    │   ├── controls.md          # tombol, grup gabungan, filter, tabel, navigasi
    │   ├── chart-selection.md   # pertanyaan -> jenis grafik, aturan grafik
    │   ├── layout-principles.md # grid, focal point, white space, alur mata, tension, arah
    │   ├── layout-and-density.md# layout per tipe dashboard, responsif
    │   ├── states-and-copy.md   # state kosong/error/basi, tulisan UI
    │   └── review-checklist.md  # daftar audit dan format laporan
    └── assets/
        └── tokens.css           # token desain awal (dark graphite default, light tersedia)
```

## Cara pasang

**Claude Code**

```bash
# untuk semua proyek
cp -r dashboard-design ~/.claude/skills/

# atau hanya satu proyek
mkdir -p .claude/skills && cp -r dashboard-design .claude/skills/
```

**Claude.ai / aplikasi Claude**

Unggah `dashboard-design.skill` (atau zip folder `dashboard-design`, dengan `SKILL.md` di dalam folder itu) lewat pengaturan Skills. Menu persisnya bisa berbeda tergantung versi aplikasi dan kebijakan organisasi.

```bash
zip -r dashboard-design.zip dashboard-design
```

## Cara pakai

Tidak perlu memanggil nama skill. Minta saja seperti biasa:

- "Bikin dashboard monitoring untuk klinik gigi 3 cabang."
- "Dashboard ini kelihatan generik, tolong unslop."
- "Audit UI dashboard ini dan urutkan perbaikannya."

Lebih banyak contoh ada di `examples/prompts.md`.

Agar hasil lebih tajam, sebutkan bisnis atau sistemnya, siapa yang memakai dan di perangkat apa, pertanyaan terpenting yang harus terjawab, dan stack yang dipakai. Kalau tidak disebut, Claude menulis asumsi di awal jawaban.

## Selera bawaan dari gambar referensi

Kalau brief tidak menentukan tampilan, skill condong ke: permukaan dark graphite dengan hairline, satu aksen, tile kompak dengan ukuran beragam, objek yang dirender atau diilustrasikan sebagai momen, dan metadata yang tenang (hitungan, timestamp, keycap). Tema terang tetap didukung. Ubah kecenderungan ini di `SKILL.md` bagian "Color rules" dan `references/refs.md`.

## Font

Font bawaan adalah **Geist** (dan **Geist Mono** untuk ID, log, timestamp) dari Google Fonts, dipasang lewat CSS variable `--font-ui` dan `--font-mono` di `assets/tokens.css`. Kalau proyekmu punya font brand sendiri, skill akan memakainya.

## Menyesuaikan

- **Gaya sendiri**: ubah `assets/tokens.css` dan `references/tokens.md`.
- **Gambar referensi**: ganti isi `references/refs/` dan perbarui `references/refs.md`. Lihat catatan hak cipta di bawah.
- **Domain tertentu**: tambahkan file di `references/` (misalnya `healthcare.md`, `logistics.md`) berisi metrik, istilah, dan pola lazim, lalu tautkan dari bagian "Reference files" di `SKILL.md`.
- **Bahasa**: instruksi ditulis dalam bahasa Inggris karena paling andal untuk model; Claude membalas dengan bahasa pengguna.

## Lisensi dan atribusi

Repo ini mengadaptasi ide dan nilai dari [unslop](https://github.com/heydamir/unslop) oleh Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0, sehingga repo ini juga memakai **CC BY 4.0**. Pertahankan kredit itu di salinan dan adaptasi. Detail di `NOTICE.md`.

**Gambar di `references/refs/` adalah karya desainer lain** dan tidak tercakup lisensi repo. Sebelum repo dibuat publik, ganti dengan gambar milikmu sendiri atau yang sudah berizin, atau cantumkan kredit dan minta izin pembuatnya.
