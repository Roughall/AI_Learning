# AI_Learning checkpoint

**Tanggal pembaruan:** 2026-11-29 (Asia/Bangkok) · **Status repository:** checkpoint riset video, setup tool lokal, dan instruksi troubleshooting Box; branch `main` terhubung ke `origin/main`.
**Sumber:** 19 Facebook Reels yang diberikan pengguna. Catatan ini merangkum caption dan pengamatan yang tersedia; bukan transkrip lengkap atau implementasi teknik video.

## Uji ulang media yang semula gagal

| Reel | Hasil uji ulang | Catatan |
|---|---|---|
| [1ChUKEMX6R](https://www.facebook.com/share/r/1ChUKEMX6R/) | Berhasil diputar dan diamati | Video Ahmad Samsul Hidayat menampilkan pemadatan konteks (indikator 162K token dan konteks tetap nyambung), Vercel `agent-browser`, perintah `agent-browser open example.com`, lalu demonstrasi pengisian formulir dan pengambilan data. Caption menyebut tiga tools, tetapi nama/urutan keseluruhan tidak cukup jelas untuk mengklaim daftar lengkap. |
| [1EeCVzQMMh](https://www.facebook.com/share/r/1EeCVzQMMh/) | Berhasil diputar dan diamati sebagian | Reel Hilmirafiff berjudul/caption tentang hal yang seharusnya tidak dilakukan saat vibe coding. Subtitle yang tertangkap menyebut dokumen, guideline, prompting, dan fitur; interpretasi sementara: tentukan spesifikasi proyek dan pedoman lebih dulu. Ini inferensi dari cuplikan subtitle, bukan transkrip terverifikasi. |
| [18HBJPdrNY](https://www.facebook.com/share/r/18HBJPdrNY/) | Gagal dibuka ulang di browser aktif | Caption dari pengamatan sebelumnya oleh Herlambang Awn: alternatif gratis dan open source untuk kloning suara dibanding langganan bulanan. Pemulihan browser gagal dengan `Accessibility state unavailable for window 526410`; detail solusi, nama proyek, dan langkah demo belum terverifikasi. Pencarian publik tidak menemukan kecocokan yang relevan. |

## Indeks 19 Reel dan informasi yang tersedia

Tingkat keyakinan di bawah mengikuti sumber yang tersedia: umumnya caption/metadata, bukan pemeriksaan penuh tiap video.

1. [18amGkAAqP](https://www.facebook.com/share/r/18amGkAAqP/) — JP Middleton; API LLM gratis dan perpindahan model.
2. [1EqPKP2BWa](https://www.facebook.com/share/r/1EqPKP2BWa/) — Sudi Mampir; voice-over gratis sebagai alternatif ElevenLabs.
3. [18vAxVJkSG](https://www.facebook.com/share/r/18vAxVJkSG/) — Syarif Furqon; membuat motion graphics dengan AntiGravity.
4. [1FzvEEc5ef](https://www.facebook.com/share/r/1FzvEEc5ef/) — Derek Holloway; workaround OpenCode terkait pembatasan coding “REA repo”; detail transkrip terpotong.
5. [19L5gWpVJj](https://www.facebook.com/share/r/19L5gWpVJj/) — IA Boss; lima plugin Claude Code untuk dicoba.
6. [19rN49qRSz](https://www.facebook.com/share/r/19rN49qRSz/) — Rifqy Yusuf Tech; animasi banyak video dengan Claude AI.
7. [18xqQLeonn](https://www.facebook.com/share/r/18xqQLeonn/) — itsjwi; lima repo untuk Claude, antara lain Humanizer, UI UX Pro Max, dan Last 30 Days; caption terpotong.
8. [1CLvBJSZFM](https://www.facebook.com/share/r/1CLvBJSZFM/) — Syaiful Amin; hari ke-12 seri yang dibuat dengan akun gratis tanpa Claude Pro.
9. [1FU843JhDE](https://www.facebook.com/share/r/1FU843JhDE/) — Unity resmi; integrasi Unity ke alur kerja AI.
10. [19zsrxNAAG](https://www.facebook.com/share/r/19zsrxNAAG/) — bukanahli127; coding bersama AI tanpa copy-paste.
11. [1HxG88qd6f](https://www.facebook.com/share/r/1HxG88qd6f/) — GithubSignals; Spritecast mengubah satu gambar menjadi karakter game.
12. [1ChUKEMX6R](https://www.facebook.com/share/r/1ChUKEMX6R/) — Ahmad Samsul Hidayat; lihat hasil uji ulang di atas.
13. [1Dy6XJj2cq](https://www.facebook.com/share/r/1Dy6XJj2cq/) — Faizal Fernandy; Codebase Memory MCP, caption mengklaim penghematan token hingga “120x” (klaim video belum diverifikasi).
14. [1Fb6FiByZD](https://www.facebook.com/share/r/1Fb6FiByZD/) — Hamza sghir Ai; AI harness, caption menawarkan tautan lewat komentar.
15. [1EidHg47yk](https://www.facebook.com/share/r/1EidHg47yk/) — Nurchl; batas AI sebelum selesai menjelaskan rencana.
16. [1EeCVzQMMh](https://www.facebook.com/share/r/1EeCVzQMMh/) — Hilmirafiff; lihat hasil uji ulang di atas.
17. [18HBJPdrNY](https://www.facebook.com/share/r/18HBJPdrNY/) — Herlambang Awn; lihat status uji ulang di atas.
18. [1Cep6UdqjE](https://www.facebook.com/share/r/1Cep6UdqjE/) — Ahmad Samsul Hidayat; repo GitHub untuk memaksimalkan AI.
19. [1EAMX7NFMW](https://www.facebook.com/share/r/1EAMX7NFMW/) — Ahmad Samsul Hidayat; proyek GitHub untuk membuat video tanpa menyunting timeline atau menyewa editor.

## Audit dan langkah lanjutan

- Daftar ini berisi topik-topik yang beragam, bukan satu teknik tunggal yang bisa direplikasi sebagai satu perubahan produk.
- Dua Reel yang diuji ulang berhasil diputar. Reel voice cloning belum berhasil dipulihkan pada browser aktif; jangan mengarang nama tool atau langkah tutorialnya.
- Sejumlah butir di indeks hanya berdasar caption/metadata lama. Angka dan klaim performa harus diperiksa pada video atau sumber proyek aslinya sebelum dijadikan persyaratan implementasi.
- Repository sebelumnya kosong. Belum ada aplikasi atau kode yang dapat dimodifikasi untuk menduplikasi teknik-teknik tersebut.
- Langkah berikutnya: pilih Reel/teknik dan hasil yang ingin diwujudkan, verifikasi tutorial lengkap dan repo/tool yang dirujuk, lalu buat spesifikasi implementasi sebelum perubahan kode.

## Progress pemasangan tool lokal (2026-11-24)

### Codebase Memory MCP

- Repo sumber: [octacity-org/codebase-memory-mcp](https://github.com/octacity-org/codebase-memory-mcp), rilis yang dipasang **2.0.1**.
- Binary Windows x64 dipasang di `%LOCALAPPDATA%\Programs\codebase-memory-mcp\codebase-memory-mcp.exe`; SHA-256 arsip diperiksa sebelum pemasangan.
- Terdaftar di konfigurasi Claude Desktop aktif sebagai `codebase-memory-mcp`; status UI Claude Desktop terverifikasi **Running**.

### Free Claude Code dan penghemat token

- Repo sumber: [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code). Dipasang **Free Claude Code 6.19.53**, **Claude Code CLI 2.1.331**, dan `uv 0.13.9`.
- **RTK 0.44.2** dipasang. Hook global didaftarkan untuk Claude Code; konfigurasi RTK juga diterapkan pada Codex. File RTK membuat `rtk gain` belum memiliki statistik pemakaian, dan pembacaan DB statistik gagal karena `Access is denied`.
- **Headroom 0.40.0** dipasang dan didaftarkan sebagai MCP untuk Claude Code serta Codex. Entri MCP lokal juga ditambahkan manual ke Claude Desktop dengan `headroom.exe mcp serve`; status UI terverifikasi **Running**.
- Konfigurasi Claude Desktop mempertahankan MCP Codebase Memory. Backup sebelum perubahan Headroom tersedia sebagai `claude_desktop_config.json.backup-headroom-20261124` di profil data Claude aktif.
- Hook/RTK otomatis memangkas keluaran shell pada Claude Code CLI. Headroom juga menyediakan alat MCP. Integrasi model Free Claude Code adalah jalur provider untuk CLI/IDE yang didukung; ia **tidak mengganti model Claude Desktop**. Di Desktop, Headroom tersedia sebagai MCP lokal.

### Status provider dan biaya

- Akun yang terlihat di Claude Desktop berstatus **Free**. Tidak ada langganan berbayar atau API key provider yang dibuat dalam proses pemasangan.
- Belum ada provider model yang disiapkan di Free Claude Code; server proxy tidak berjalan. Penggunaan CLI melalui FCC belum siap sampai provider dipilih dan dihubungkan.
- Klaim “gratis” berlaku untuk binary/open-source tool dan tier gratis provider. Kuota/ketentuan setiap provider berbeda, dan penggunaan key berbayar dapat menimbulkan biaya provider. Belum ada kredensial atau penggunaan provider melalui FCC pada checkpoint ini.
- Pemasangan diverifikasi melalui versi binary, output installer, dan status **Running** di UI Claude Desktop. Tidak ada kode aplikasi yang ditambahkan ke repo ini.

## Instruksi screenshot error dari Box (2026-11-29)

Untuk pekerjaan di repo ini, jika terjadi error, hasil tidak sesuai, atau pekerjaan terhenti, periksa folder Box `[screenshoot_error]` terlebih dahulu. Cari screenshot terbaru yang cocok dengan proyek dan tugas, tampilkan serta analisis sebelum melanjutkan diagnosis. Jangan meminta pengguna mengirim ulang screenshot lewat chat jika file yang relevan dapat diakses di Box. Jika tidak ada screenshot yang cocok atau folder/file tidak dapat diakses, lanjutkan dari log dan hasil yang tersedia.

Instruksi lengkap untuk sesi kerja berikutnya juga disimpan di `AGENTS.md`. Ini mengarahkan pemeriksaan saat error ditemukan selama pekerjaan; bukan pemantau latar belakang yang memberi notifikasi saat file baru diunggah.
