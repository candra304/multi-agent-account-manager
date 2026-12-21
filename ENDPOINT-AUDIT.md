# Audit Endpoint Keluar — CANDRA Agent Manager v1.0.0

Fork bersih milik Candra dari Multi-Agent Account Manager v0.9.11.
Tujuan dokumen ini: membuktikan **tidak ada data yang bocor ke pembuat
aslinya**. Semua kendali ada di pemilik fork.

## Yang dihapus / diputus dari versi asli

| Jalur asli | Status di versi Candra |
| --- | --- |
| Telemetri ke server penulis (`/v1/telemetry/batch`, installId/platform/versi/hitungan fitur, default menyala) | **Dihapus dari kode** — `record_feature`, loop observability, dan fungsi kirim jadi no-op; UI saklar telemetri dihilangkan |
| Unggah laporan diagnostik ke server penulis (`/v1/diagnostics/report`) | **Dihapus** — diagnostik hanya pratinjau/ekspor file lokal |
| Server resmi penulis (cloud account, Pro, sponsor, lotere) via `DIEHAO_SERVER_URL` | **Diputus** — `official_server_url()` selalu `None`, tidak ada env yang bisa menyalakannya |
| Relay sinkronisasi resmi penulis via `MAAM_RELAY_URL` | **Diputus** — relay hanya jalan kalau user mengisi URL relay miliknya sendiri |
| Adapter situs jarak jauh bertanda tangan Pro (`DIEHAO_PRO_PUBLIC_KEY_B64`) | **Diputus** — tidak ada sinkronisasi adapter dari server mana pun |
| Modul Pro tertutup yang disuntik saat build resmi | **Tidak ada** — workflow build hanya dari source terbuka repo ini |
| Update dari repo penulis | **Dialihkan** ke `candra304/multi-agent-account-manager`, dan cek update **manual saja** (tidak otomatis berkala) |
| Fetch `community.json` / `thanks.json` / sponsor dari repo/server penulis, link QQ/WeChat/Telegram penulis | **Dihapus** — tidak ada fetch komunitas/sponsor; workflow sync sponsor dinonaktifkan (manual saja, URL kosong) |
| Lookup IP keluar (ipinfo.io, api.ipify.org, ip-api.com, 1.1.1.1) saat tes proxy | **Dihapus** — tes proxy tidak lagi membocorkan IP keluar ke pihak ketiga |
| Pencarian DuckDuckGo oleh desktop tool | **Dinonaktifkan** — query agent tidak dikirim ke mesin pencari pihak ketiga |
| Terjemahan gratis Google sebagai default | **Bukan default lagi** — default memakai akun AI milik user sendiri; Google Translate hanya kalau user memilihnya sendiri di Pengaturan |

## Tujuan keluar yang tersisa

Hanya tiga kelompok: platform AI yang user login sendiri, layanan yang user
atur sendiri, dan GitHub milik user untuk update manual.

| Tujuan | Kapan jalan | Data yang dibawa | Pengendali |
| --- | --- | --- | --- |
| `muse.ai`, `*.meta.com`, `accountscenter.meta.com`, gateway Meta | Saat user login/memakai akun Muse-nya | Cookie sesi akun itu, pesan, media yang user kirim | Meta (akun user) |
| `app.hark.com`, `hark.com` | Saat user login/memakai akun Hark | Sesi + pesan akun itu | Hark (akun user) |
| `cue.im`, `api.manus.im`, `manus.im`, `files.cue.ai` | Saat user login/memakai akun Cue/Manus | Sesi + pesan/media akun itu | Cue/Manus (akun user) |
| `chatgpt.com`, `auth.openai.com`, `api.openai.com` | Saat user login/memakai akun ChatGPT / API key sendiri | Sesi atau API key user, pesan | OpenAI (akun user) |
| `gemini.google.com`, `accounts.google.com`, `generativelanguage.googleapis.com` | Saat user login/memakai akun Gemini | Sesi + pesan akun itu | Google (akun user) |
| `doubao.com`, `accounts.doubao.com`, `api-normal.doubao.com`, `cdn.doubao.com` | Saat user login/memakai akun Doubao | Sesi + pesan akun itu | Doubao (akun user) |
| Preset API/situs kustom (DeepSeek, Kimi, Grok, Claude, OpenRouter, dll.) | Hanya kalau user menambahkan sendiri | API key/cookie yang user masukkan, pesan | Penyedia pilihan user |
| WebDAV (mis. Jianguoyun/Nextcloud/NAS) | Hanya kalau user mengisi URL + menyalakan sync (default mati) | Snapshot sinkronisasi terenkripsi AES-256-GCM | Server pilihan user |
| Self-hosted sync (`sync-server/`, `sync-server-cf/`) | Hanya kalau user deploy + mengisi URL servernya sendiri | Snapshot terenkripsi, akun sync buatan user | Server milik user |
| Relay Cloudflare (`relay-worker/`) | Hanya kalau user deploy + mengisi URL relay-nya sendiri | Ciphertext sementara (kunci sekali pakai hanya di QR/string sync) | Akun Cloudflare user |
| GitHub Gist / HTTP endpoint sync | Hanya kalau user mengisi token/URL sendiri | Snapshot terenkripsi | Akun user |
| Proxy per akun (HTTP/SOCKS5, sing-box, Clash) | Hanya kalau user mengisi proxy | Trafik platform diarahkan lewat proxy pilihan user | Penyedia proxy user |
| LAN QR sync | Saat user memindai QR di jaringan lokal | Snapshot terenkripsi AES-256-GCM, kedaluwarsa 3 menit | Perangkat user sendiri |
| `api.github.com` + `github.com/candra304/...` (cek update) | **Manual saja**, saat user menekan cek update | Versi aplikasi (User-Agent), tanpa akun/cookie | GitHub / repo Candra |
| `translate.googleapis.com` | Hanya kalau user memilih mesin "gratis" di Pengaturan lalu menekan terjemah | Teks yang diterjemahkan | Google |
| Probe latensi proxy `generate_204` (gstatic/Cloudflare) | Saat user menekan tes proxy/latensi | Request kosong lewat proxy yang dites; tanpa data akun | Google/Cloudflare |
| DNS-over-HTTPS (Cloudflare/Google/AliDNS) | Hanya fallback saat host media ter-resolve ke fake-IP lewat proxy | Nama host media saja | Cloudflare/Google/AliDNS |
| IM bridge QQ/WeChat (`bots.qq.com`, `api.sgroup.qq.com`, `ilinkai.weixin.qq.com`) | Default kosong/mati; hanya kalau user membuat bot + mengisi token sendiri | Pesan grup yang user hubungkan | Akun bot user |
| MCP server lokal `127.0.0.1` | Default mati; localhost saja + bearer token | Tool lokal untuk agent di mesin yang sama | Mesin user |
| Browser extension pendamping | Hanya kalau user memasangnya sendiri | Komunikasi lokal dengan aplikasi desktop | Mesin user |

## Catatan jujur

- Aplikasi ini tetap memegang cookie login akun-akun yang user masukkan,
  karena memang itu cara kerjanya. Bedanya: kode yang memegang cookie itu
  sekarang terbuka penuh di repo Candra, build-nya dari repo Candra, dan
  tanda tangan APK-nya kunci Candra — penulis asli tidak punya jalur masuk.
- Protokol Muse/Hark/Cue yang dipakai tidak resmi; risiko akun ditandai
  platform tetap ada dan tidak berubah oleh fork ini.
- Namespace internal plugin Android masih `com.ldjx.accountmanager`
  (nama kelas library, bukan identitas aplikasi). Identitas aplikasi yang
  terpasang adalah `com.candra.agentmanager`.
