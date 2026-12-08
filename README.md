# Sky Raid — Game Vibes untuk Omarchy

Pixel-art plane shooter: terbang melintasi pantai koral, sungai rimba, badai
gurun, fjord beku, dan gunung api. Tembak fighter, bomber, tank, pasukan, dan
flak; kumpulkan power-up, bom, nyawa, dan medali; kalahkan boss di akhir
tiap-tiap dari lima tahap.

Game ini adalah porting untuk [Game Vibes](https://omarchy.org/) (Omarchy)
dari game **"sky raid"** di store Omalauncher oleh Simon Schubert. Logika,
sprite, palet, rumus tanah prosedural, dan stringnya disalin dari karya
asli tersebut, lalu digambar ulang dengan three.js (texture terrain yang
di-scroll GPU + sprite texture + instanced bullets) supaya gerakannya
ringan. Suara efek besar memakai berkas asli dari karya asli; suara
tembakan, ledakan kecil, dan efek lainnya disintesis dengan WebAudio.

![Gameplay Sky Raid](screenshots/gameplay.png)

*Gameplay — jet menembak fighter dan mengambil power-up di Tahap 1, Pantai Koral.*

## Tentang pembuatan game ini

- **Dibuat dengan skill Omarchy** — game ini dibangun memakai skill resmi
  Omarchy **`omarchy-make-game`** (template dan kerangka Game Vibes):
  layar judul/pause/game-over, loop fixed-step, penyimpanan skor, dan
  cara kembali ke daftar Game Vibes mengikuti template tersebut.
- **Diadopsi dari Omalauncher** — gameplay, sprite, palet tahap, rumus
  tanah prosedural, string, dan suara efek besarnya saya ambil dan
  adopsi/porting dari game **"Sky Raid"** yang ada di store Omalauncher,
  karya Simon Schubert (MIT — lihat bagian lisensi di bawah), lalu
  digambar ulang dengan three.js agar ringan dimainkan di desktop.

> Built with Omarchy's `omarchy-make-game` skill. The game itself is
> adopted and ported from "Sky Raid" in the Omalauncher store by
> Simon Schubert (MIT).

<img src="screenshots/title.png" alt="Layar judul Sky Raid dengan daftar tahap" width="720">

*Layar judul — memilih tahap sebelum terbang.*

## Cara install

Di Omarchy, lewat menu **Install > Gaming > Game Vibes** lalu masukkan URL
repo ini, atau langsung dari terminal:

```sh
omarchy games vibes install https://github.com/natedekaka/omarchy-sky-raid-game.git
```

Perintah itu meng-clone repo ini ke `~/Games/vibes/sky-raid` dan membukanya
di Game Vibes. Setelah itu Sky Raid selalu tersedia di daftar Game Vibes:

```sh
omarchy games vibes launch sky-raid   # atau buka Game Vibes dari app launcher (Super + Space)
```

Memperbarui: `omarchy games vibes update` ·
Menghapus: `omarchy games vibes remove sky-raid`

## Kontrol

- **Panah / WASD** atau **seret mouse** — mengendalikan jet (senapan menembak otomatis, naik level tiap power-up)
- **Space / B** — bom layar (membersihkan peluru dan melukai semua musuh)
- **↑ ↓ / 1–5** di layar judul — memilih tahap (terbuka setelah boss tahap sebelumnya dikalahkan)
- **Esc / P** — pause · **Q** dari pause — kembali ke daftar Game Vibes · **M** — suara · **?** — bantuan

Skor terbaik, tahap yang terbuka, skor per tahap, dan pilihan suara
tersimpan lokal di browser (localStorage).

## Sumber dan lisensi

Karya asli: `apps/simonschubert/sky-raid/app.owl` di
[github.com/SimonSchubert/omarchy-widgets](https://github.com/SimonSchubert/omarchy-widgets)
(store Omalauncher), oleh Simon Schubert.

- **Kode, sprite, palet, rumus, dan string game** — MIT License,
  Copyright (c) 2026 Simon Schubert and contributors. Teks lengkapnya di
  berkas [`LICENSE`](LICENSE) repo ini, sesuai syarat MIT.
- **Porting ini** (HTML/three.js) — ditulis untuk repo ini dan ikut
  dilisensikan di bawah MIT yang sama.
- **Efek suara** (`assets/*.ogg`) — dari
  [Google Sound Library](https://actions.google.com/sounds), dilisensikan
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), dipangkas dan
  di-encode ulang oleh penulis karya asli. Atribusi di berkas
  [`NOTICE`](NOTICE).

Tidak ada aset dari game komersial lain di repo ini: semua gambar digambar
dari peta piksel karya asli, dan semua suara berasal dari dua sumber
berlisensi di atas.
