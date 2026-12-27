<div align="center">

<img src="docs/assets/2.0/banner.en.jpg" alt="Muse4AI — Satu founder. Satu tim AI utuh." width="100%" />

# Muse4AI

### Satu founder. Satu tim AI utuh.

Muse4AI adalah aplikasi desktop gratis dan open-source yang mengubah setiap akun Muse kamu menjadi seorang karyawan AI bernama — dengan identitas, memori, dan skill-nya sendiri — dan membiarkan Claude, ChatGPT, Cursor, atau agen MCP / REST lainnya memberi tugas dan mengelolanya.

[**Website**](https://muse4ai.andrewbabo.com) ·
[**Tim AI**](https://muse4ai.andrewbabo.com/workforce) ·
[**Unduh**](https://muse4ai.andrewbabo.com/download) ·
[**Panduan**](https://muse4ai.andrewbabo.com/docs) ·
[**Untuk agen**](https://muse4ai.andrewbabo.com/agents) ·
[Changelog](CHANGELOG.md) ·
[Tiếng Việt](docs/README-vi.md) ·
[简体中文](https://muse4ai.andrewbabo.com/zh/docs) ·
[日本語](docs/README-ja.md)

![lisensi MIT](https://img.shields.io/badge/license-MIT-2D664D?style=flat-square)
![versi 2.1.1-beta.4 · beta publik](https://img.shields.io/badge/version-2.1.1--beta.4%20%C2%B7%20public%20beta-B4762B?style=flat-square)
![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%2F%2011-1A50D7?style=flat-square)
![Linux x64 eksperimental](https://img.shields.io/badge/Linux%20x64-experimental-5F5A52?style=flat-square)
![macOS arm64 eksperimental](https://img.shields.io/badge/macOS%20arm64-experimental-5F5A52?style=flat-square)
![tes 1.334](https://img.shields.io/badge/tests-1%2C334-2D664D?style=flat-square)

</div>

> Muse4AI 2.0 sedang dalam beta publik. Windows sudah diuji dengan Muse asli; build Linux dan macOS masih eksperimental. Ini adalah proyek riset independen, tidak berafiliasi dengan Meta atau Muse. Aplikasi ini bekerja dengan akun Muse kamu sendiri, dan mematuhi ketentuan Muse adalah tanggung jawab kamu. Bukan untuk penggunaan komersial.

**2.1.1-beta.4:** [GitHub EXE · ZIP · Linux · macOS](https://github.com/andrew-babo/muse4ai/releases/tag/v2.1.1-beta.4).

> **Catatan repo ini:** Repositori ini dibuat dari kode sumber [andrew-babo/muse4ai](https://github.com/andrew-babo/muse4ai). README ini ditulis ulang dalam Bahasa Indonesia oleh pemilik repo ini. Kode, lisensi, dan kredit pembuat aslinya tetap dipertahankan — lihat bagian [Lisensi](#lisensi).

### Muse Video 2 & Image 2. Agen kamu, alur kerja yang sama.

Muse mengambil langkah kreatif baru. Muse4AI menghubungkan agen kamu ke Muse melalui akun kamu sendiri — termasuk Muse Video 2 dan Muse Image 2 saat tersedia untuk kamu. Beri tugas ke agen, lanjutkan pekerjaanmu, dan terima kembali hasilnya dalam bentuk file.

Meta mengumumkan klip hingga 30 detik dengan audio tersinkron di Muse Video 2. Ketersediaan dan durasi sebenarnya bergantung pada akun Muse dan permintaan kamu; Muse4AI tidak memilih model dan tidak menjamin 30 detik. Sampel Muse4AI sebelumnya berdurasi 8–10 detik.

[Yang baru di Muse — pengumuman Meta](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/).

## Satu tugas, dari awal sampai selesai

<img src="docs/assets/2.0/demo-assign-task.en.gif" alt="Empat tangkapan layar asli Muse4AI: tim, memberi tugas ke Scriptwriter, daftar tugas dengan kode, dan jawaban di dalam tugas" width="100%" />

Kamu memberi tugas ke seorang karyawan dengan menyebut namanya, dalam bahasa sehari-hari. Pekerjaan itu menjadi sebuah tugas dengan kode seperti `V-0012`; karyawan menjawab dengan identitas, memori, dan skill-nya sendiri, dan jawaban beserta file-nya disimpan bersama tugas di komputermu.

## Mulai cepat

1. **Instal.** Windows 10 / 11: jalankan installer dari [halaman unduhan](https://muse4ai.andrewbabo.com/download). Belum ditandatangani: **More info → Run anyway** (SHA-256 ada di halaman unduhan). Linux x64 dan macOS (Apple silicon), eksperimental: arsip ada di halaman yang sama — [Linux](https://muse4ai.andrewbabo.com/docs/install-linux) · [macOS](https://muse4ai.andrewbabo.com/docs/install-macos).
2. **Tambahkan akun Muse.** Buka **Accounts → Add account** lalu masuk ke Muse di jendela yang terbuka. [Langkah demi langkah](https://muse4ai.andrewbabo.com/docs/add-muse-account).
3. **Buat karyawan.** Buka **Employees → Create employee**, pilih akun itu dan sebuah handle seperti `@scriptwriter`. [Karyawan Muse](https://muse4ai.andrewbabo.com/docs/employees).
4. **Hubungkan agen kamu.** Buka **Settings → API & agent**. Arahkan agen MCP ke alamat di bawah ini dan setujui dengan kode 6 digit yang ditampilkan, atau buat API key (`msk_…`). [Pengaturan untuk setiap agen](https://muse4ai.andrewbabo.com/agents).

```json
{
  "mcpServers": {
    "muse4ai": {
      "url": "http://127.0.0.1:47821/mcp"
    }
  }
}
```

5. **Beri tugas pertama.**

```bash
# dari terminal atau skrip
muse4ai login
muse4ai assign scriptwriter "Write three opening lines for the launch video" --request-id launch-01 --wait
```

```text
# atau dalam bahasa sehari-hari, ke agen yang terhubung lewat MCP
Ask @scriptwriter for three opening lines for the launch video, wait for the answer, then show it to me with the task code.
```

## Apa itu karyawan Muse4AI?

Karyawan Muse4AI adalah profil yang bertahan lama — identitas, soul, memori, dan skill, disimpan sebagai file yang bisa kamu baca dan edit — yang bekerja pada satu akun Muse kamu dalam satu waktu.

<img src="docs/assets/2.0/employee-profile.en.jpg" alt="Apa yang dimiliki profil karyawan: Soul, Identity, Memory, Skills, dan Backups" width="100%" />

| Bagian | Tersimpan di | Isinya |
| --- | --- | --- |
| Identity | `IDENTITY.md` | Siapa dia dan pekerjaan yang kamu berikan |
| Soul | `SOUL.md` | Cara dia berbicara dan apa yang dia pedulikan |
| Memory | `MEMORY.md` · `memory/` | Apa yang dia pelajari tentang kamu dan pekerjaanmu |
| Skills | `skills/` | Panduan cara kerja yang kamu tambahkan, dipakai lagi di setiap tugas |
| Backups | komputermu | 30 snapshot terbaru; pulihkan yang mana saja atau ekspor sebagai ZIP |

Satu karyawan memakai satu akun Muse dalam satu waktu, dan satu akun bekerja untuk paling banyak satu karyawan. Tim kamu sebesar jumlah akun Muse yang kamu miliki.

## Ganti akun. Karyawan tetap.

Seorang karyawan AI tidak boleh hilang hanya karena satu akun bermasalah.

<img src="docs/assets/2.0/keep-the-employee.en.jpg" alt="Maskot Muse4AI membawa buku catatannya melintasi jembatan kecil dari satu rumah kecil ke rumah lainnya" width="100%" />

| ✅ Ikut bersama karyawan | ➖ Tetap di akun lama |
| --- | --- |
| Identity, Soul, dan file home lainnya | Percakapan Muse lama — tindak lanjut memulai percakapan baru dengan ringkasan singkat |
| Memory — MEMORY.md dan semua yang ada di bawah memory/ | Proses masuk dan koneksi akun ke layanan lain |
| Skill yang kamu tambahkan | File pengaturan akun itu sendiri — dicadangkan, tidak pernah ditulis ke akun lain |
| Handle, kode tugas, dan riwayat tugas di Muse4AI | Batas penggunaan — setiap akun Muse tetap punya batasnya sendiri, yang ditetapkan oleh Muse |
| Setiap backup yang sudah ada di komputermu |  |

<img src="docs/assets/2.0/demo-switch-account.en.gif" alt="Tiga tangkapan layar asli: Scriptwriter di Akun A, dialog ganti akun dengan pratinjaunya, karyawan yang sama di Akun B dengan perubahan di riwayatnya" width="100%" />

> Mengganti akun tidak menambah penggunaan dan bukan cara untuk mengakali batas Muse. Gunakan hanya akun yang memang milikmu, dan ikuti ketentuan Muse.
>
> [Cara kerja pergantian akun, langkah demi langkah →](https://muse4ai.andrewbabo.com/docs/switch-account)

## Cara semuanya terhubung

<img src="docs/assets/2.0/one-person-company.en.jpg" alt="Kamu bertanya ke agenmu dengan bahasa sehari-hari; agen menjangkau Muse4AI di komputermu lewat MCP, REST, atau baris perintah; Muse4AI memberi tugas ke setiap karyawan di akun Muse-nya masing-masing; hasil kembali dengan kode tugas" width="100%" />

```text
  Kamu ──▶ agen kamu (Claude · ChatGPT · Cursor · Codex · n8n · skrip)
                 │   MCP · REST · CLI          bertanya dengan bahasa sehari-hari
                 ▼
        ┌───────────────────────────┐   profil, tugas, backup, library,
        │  Muse4AI di komputermu    │   kunci, dan riwayat tetap di disk kamu
        └───────────────────────────┘
           │            │            │      satu karyawan ↔ satu akun Muse kamu
     @scriptwriter   @designer   @researcher
           └────────────┴────────────┘
                 ▼
               Muse  (yang berpikir, di bawah batas masing-masing akun)
```

Tidak ada yang diteruskan lewat server yang kami jalankan, tidak ada akun Muse4AI, dan tidak ada telemetri — satu-satunya panggilan ke situs kami adalah untuk memeriksa versi baru. Aplikasi ini berbicara dengan Muse dari mesinmu dengan sesi masuk kamu sendiri dan menyimpan datanya di `%APPDATA%\MuseStudio` (Windows), `~/.config/MuseStudio` (Linux), atau `~/Library/Application Support/MuseStudio` (macOS). Muse, dan perusahaan di balik agen kamu, tetap memproses apa yang kamu kirimkan ke mereka.

## Apa yang bisa dilakukan agen kamu

Setiap agen mendapatkan kuncinya sendiri atau koneksinya sendiri, dan kamu yang memilih apa yang boleh mereka lakukan. Kunci yang hanya boleh memberi tugas hanya bisa melihat tugas yang dia berikan.

Tiga cara masuk: [MCP](https://muse4ai.andrewbabo.com/docs/mcp-tools) dengan 33 tool, [REST](https://muse4ai.andrewbabo.com/docs/employee-api) di bawah `/v1` dengan file OpenAPI, dan [baris perintah `muse4ai`](https://muse4ai.andrewbabo.com/docs/cli) dengan 19 perintah.

Izin saling bertingkat: `read` (hanya melihat status) → `generate` (membuat dan membatalkan) → `staff` (mengelola karyawan). Berikan `staff` hanya ke tool yang kamu percaya seperti dirimu sendiri.

| Untuk melakukan ini | MCP | REST | `muse4ai` |
| --- | --- | --- | --- |
| Melihat tim | `employee_list` | `GET /v1/employees` | `employees` |
| Memberi tugas | `task_create` | `POST /v1/tasks` | `assign` |
| Menunggu jawaban | `task_wait` | `GET /v1/tasks/{code}/wait` | `wait` |
| Mengirim tindak lanjut | `task_reply` | `POST /v1/tasks/{code}/messages` | `reply` |
| Mengganti akun | `employee_set_account` | `POST /v1/employees/{ref}/account` | `swap` |
| Membuat gambar atau video | `muse_generate` | `POST /v1/jobs` | — |

Untuk mesin: `GET /v1/openapi.json` di aplikasi yang sedang berjalan, [llms.txt](https://muse4ai.andrewbabo.com/llms.txt), dan Skill di `agent-kit/`.

## Tim yang bisa kamu bangun

<img src="docs/assets/2.0/teams.en.jpg" alt="Lima contoh tim — pemasaran, penjualan, teknik, studio kreatif, riset dan operasional — dan kartu untuk tim buatanmu sendiri" width="100%" />

Departemen di sini hanyalah cara kamu memberi nama dan mengelompokkan karyawan — Muse4AI tidak punya bagan organisasi bawaan, dan karyawan tidak saling menyerahkan pekerjaan. Agen kamu, atau kamu sendiri, adalah manajernya.

| Tim | Contoh peran |
| --- | --- |
| Departemen AI pemasaran | `@strategist` `@social-writer` `@seo` |
| Departemen AI penjualan | `@lead-research` `@outreach` `@sales-report` |
| Departemen AI teknik | `@architect` `@qa` `@docs-writer` |
| Studio kreatif AI | `@creative-director` `@storyboard` `@scriptwriter` |
| Departemen AI riset & operasional | `@research-analyst` `@ops-assistant` `@knowledge` |

[Halaman tim AI](https://muse4ai.andrewbabo.com/workforce) berisi penjelasan singkat untuk setiap tim dan apa yang mereka butuhkan dari luar Muse4AI; lihat juga [18 kasus penggunaan](https://muse4ai.andrewbabo.com/use-cases).

## Semua dari 1.0 masih ada di sini

Versi 2.0 menambahkan tim di atas 1.0 dan tidak menggantikan apa pun: Studio, Queue, Batches, Library di disk kamu, video lebih panjang (sampai 6 langkah, sekitar 60 detik per rantai), beberapa akun Muse dengan proxy masing-masing, akses jarak jauh lewat tunnel atau domain kamu sendiri, serta `muse_generate` dan `muse_chat` untuk agen. [Semua fitur →](https://muse4ai.andrewbabo.com/features)

## Tangkapan layar

<table>
  <tr>
    <td width="50%"><img src="content/shots/employees-team.en@1x.webp" alt="Employees — tim, setiap akun, apa yang sedang dikerjakan, backup terakhir." width="100%" /></td>
    <td width="50%"><img src="content/shots/employee-page.en@1x.webp" alt="Seorang karyawan — Identity, Soul, Memory, dan skill yang bisa kamu buka dan edit." width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><b>Employees</b> — tim, setiap akun, apa yang sedang dikerjakan, backup terakhir.</td>
    <td align="center"><b>Seorang karyawan</b> — Identity, Soul, Memory, dan skill yang bisa kamu buka dan edit.</td>
  </tr>
  <tr>
    <td width="50%"><img src="content/shots/task-detail.en@1x.webp" alt="Sebuah tugas — permintaan, jawaban, file, dan kotak tindak lanjut." width="100%" /></td>
    <td width="50%"><img src="content/shots/settings-api-staff.en@1x.webp" alt="API & agent — satu kunci per agen, dengan izin yang kamu pilih." width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><b>Sebuah tugas</b> — permintaan, jawaban, file, dan kotak tindak lanjut.</td>
    <td align="center"><b>API & agent</b> — satu kunci per agen, dengan izin yang kamu pilih.</td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="content/shots/studio-video.en@1x.webp" alt="Studio — tulis prompt, lampirkan referensi, jalankan." width="100%" /></td>
    <td width="50%"><img src="content/shots/queue-list.en@1x.webp" alt="Queue — status langsung, thumbnail, pratinjau cepat." width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><b>Studio</b> — tulis prompt, lampirkan referensi, jalankan.</td>
    <td align="center"><b>Queue</b> — status langsung, thumbnail, pratinjau cepat.</td>
  </tr>
  <tr>
    <td width="50%"><img src="content/shots/library-grid.en@1x.webp" alt="Library — semua yang kamu buat, di disk kamu." width="100%" /></td>
    <td width="50%"><img src="content/shots/batch-list.en@1x.webp" alt="Batches — banyak prompt sekaligus." width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><b>Library</b> — semua yang kamu buat, di disk kamu.</td>
    <td align="center"><b>Batches</b> — banyak prompt sekaligus.</td>
  </tr>
</table>

## Apa yang kami ukur

|  | Apa | Kondisi |
| --- | --- | --- |
| **20** | tugas sekaligus untuk satu karyawan | Di Muse asli, satu karyawan pada satu akun: 20 dari 20 selesai setelah 31 detik, tanpa jawaban yang tertukar (07/12/2026). |
| **96–190 dtk** | untuk memindahkan karyawan ke akun lain | Dua kali pergantian akun asli: 96 detik dengan “Clean, then load”, 190 detik dengan “Load on top”. Setelah itu karyawan menjawab siapa dirinya di akun baru. |

## Batasan, privasi, dan keamanan

- Setiap giliran dalam sebuah tugas adalah satu jawaban Muse dan dihitung terhadap batas penggunaan akun itu. Muse4AI tidak mengubah batas apa pun.
- Aplikasi bekerja selama komputermu menyala dan aplikasi terbuka. Jadwal dan serah terima antar karyawan adalah tugas agen kamu.
- Jawaban ditampilkan seperti yang ditulis Muse. Muse4AI tidak memeriksa fakta — verifikasi apa pun yang penting sebelum kamu menggunakannya.
- Aplikasi ini menggerakkan sesi Muse kamu yang sudah masuk, dan bisa rusak saat Muse mengubah situsnya.

## Roadmap

Niat, bukan janji; tanpa tanggal.

- Masuk ke Muse asli yang sudah diuji di Linux dan macOS, supaya build itu bisa keluar dari label “eksperimental”.
- Installer Windows yang ditandatangani kode dan aplikasi macOS yang dinotarisasi.

## Bangun sendiri

```bash
cd desktop            # Node.js 22+, tanpa modul native
npm install
npm test              # 1.334 tes
npm run build && npm start
npm run package:win   # ZIP Windows + input installer
npm run package:linux # tar.gz Linux x64 (eksperimental)
npm run package:mac   # zip macOS arm64 (eksperimental, di Mac)
```

Di setiap push dan setiap Senin, GitHub Actions menjalankan ulang tes, pemeriksaan tipe, pemindaian dependensi dan secret, serta memeriksa installer yang diumumkan terhadap SHA-256 yang dipublikasikan.

## Komunitas

Bug dan ide: [buka issue](https://github.com/andrew-babo/muse4ai/issues/new/choose) dalam Bahasa Inggris atau Vietnam. Untuk membantu: [CONTRIBUTING.md](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md). Laporan keamanan, secara pribadi: [SECURITY.md](SECURITY.md).

## Lisensi

[MIT](LICENSE) © 2026 Andrew Babo. Pemberitahuan pihak ketiga: `desktop/LICENSES/`. “Meta” dan “Muse” adalah merek dagang pemiliknya. Maskot adalah ilustrasi yang dibuat AI; tangkapan layar adalah aplikasi asli dengan data uji — [sumber](docs/assets/2.0/README.md).
