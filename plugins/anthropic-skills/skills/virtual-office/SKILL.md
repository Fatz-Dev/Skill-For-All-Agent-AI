---
name: virtual-office
description: "Skill lintas-agent (bukan khusus satu asisten/produk AI tertentu) untuk menghasilkan \"Virtual Office\" — lingkungan kantor 3D interaktif (three.js) bergaya isometrik/low-poly yang portabel, tanpa server dan tanpa AI di dalam produknya. Arah dan cakupan hasil sepenuhnya mengikuti keinginan pengguna. Mencakup empat fitur inti: Virtual Office Environment (zona kerja, ruang rapat kaca, pantry, lounge, resepsionis), Interactive Characters (avatar dengan name tag, status, gelembung chat, emoji), Interactive Objects (komputer, kursi, sofa, mesin kopi, pintu, papan tulis, dll.), dan Interactive Controls (mouse, keyboard, sentuh, kamera). Bisa dipasang ke proyek apa pun (vanilla JS, React, Vue, Svelte, Angular, Next/Nuxt, HTML tunggal), dikembangkan lewat plugin dan data layout, dan opsional tersambung ke database lewat storage adapter. Pakai saat user ingin membuat, mengubah, atau memperluas visual kantor virtual, dengan agent AI apa pun yang sedang digunakan."
---

Virtual Office adalah **pustaka visual interaktif**, bukan aplikasi server, dan bukan produk dari satu vendor/asisten AI
tertentu. Skill ini berisi instruksi netral yang bisa dibaca dan dijalankan oleh agent AI apa pun untuk menghasilkan kode
yang ditanam ke proyek user, lalu dibuka lewat dev server/bundler milik proyek itu atau langsung dari satu file HTML.
Pengembangan sepenuhnya mengikuti keinginan pengguna — preset gaya di bagian "Target tampilan akhir" hanya titik awal,
bukan batasan.

## Prinsip
1. **Untuk agent AI apa pun, tidak terikat satu produk**: instruksi ditulis netral dan tidak menyebut atau mengasumsikan
   nama produk/asisten AI tertentu. Pakai alat yang tersedia pada agent Anda (menulis file, menjalankan shell,
   browser/tangkapan layar) tanpa mengasumsikan nama alat tertentu. Skill dapat disimpan di folder skill/instruksi milik
   agent, di folder proyek, atau dipakai langsung sebagai spesifikasi oleh agent AI manapun yang sedang dipakai pengguna.
2. **Produk murni visual & interaktif**: tidak ada kaitan dengan AI, agent, sesi pengembangan, atau pemantauan aktivitas
   apa pun. Karakter hanya bergerak karena input pengguna atau logika simulasi lokal.
3. **Tanpa server bawaan**: tidak ada daemon, port, atau tunnel. Pratinjau lewat dev server proyek atau build IIFE
   (`file://`).
4. **Agnostik framework**: inti (`core/`) adalah JavaScript/TypeScript murni yang hanya bergantung pada `three`.
5. **Digerakkan data & dapat diperluas**: layout, tema, karakter, dan objek didefinisikan lewat data dan plugin, sehingga
   kantor dapat disesuaikan keinginan pengguna tanpa mengubah inti.
6. **Database opsional**: bawaan hanya memori/`localStorage`; database baru dipasang bila diminta.

## Alur kerja agent
1. **Tangkap keinginan user** — maksimal beberapa pertanyaan singkat, hanya yang benar-benar menentukan hasil: gaya
   (preset di bawah), ukuran/zona yang diinginkan, jumlah dan nama karakter, framework target, perlu database atau tidak.
   Bila user tidak menjawab, pakai bawaan: preset `isometric-cutaway`, lima karakter, deteksi framework otomatis,
   penyimpanan `local`.
2. **Deteksi proyek** (baca saja): `package.json`, bundler, TypeScript/JS, package manager, ada tidaknya `three`. Tanpa
   `package.json` → mode HTML tunggal.
3. **Hasilkan** data layout + tema → kode inti → pembungkus framework → storage adapter → plugin contoh (lihat "Struktur hasil").
4. **Pasang dependensi minimal**: hanya `three`. Mode tanpa bundler menyalin `three.module.js` ke `vendor/` agar jalan
   offline; jangan memakai CDN saat runtime.
5. **Verifikasi** dengan checklist di bawah (jalankan, buka, periksa konsol; bila ada alat tangkapan layar, bandingkan
   dengan "Target tampilan akhir").
6. **Laporkan singkat** dalam bahasa user: file yang dibuat, potongan kode pemakaian (3–6 baris), kontrol utama, dan
   langkah lanjutan (plugin, layout baru, database).

Permintaan lanjutan yang umum: *tambah objek/aktivitas/karakter/tema*, *ubah layout/zona*, *ganti preset gaya*,
*hubungkan penyimpanan*, *periksa kualitas*. Tulis hanya ke direktori target (bawaan `src/virtual-office/` untuk proyek
framework, `./virtual-office/` untuk HTML tunggal); jangan menimpa berkas yang sudah ada tanpa menunjukkan perbedaannya.

## Target tampilan akhir
Arah visual: **kantor isometrik/2.5D yang hidup** — potongan ruangan (cutaway) dengan lantai dan perabot terlihat jelas
dari atas, banyak detail kecil, dan penghuni yang tersebar di berbagai zona. Tingkat kerumitan visual boleh bervariasi per
preset — dari vektor datar sederhana, low-poly playful, sampai cutaway yang lebih rapi dengan bayangan & refleksi
lembut — selama performa (instancing, target 60 fps) tetap dijaga. Referensi diambil sebagai *arah gaya*, bukan untuk
ditiru persis; buat aset, merek, dan karakter orisinal (logo/papan nama memakai merek fiktif atau placeholder).

### Preset gaya (kombinasi tema + layout + kamera)
| Preset | Ciri visual |
|---|---|
| `isometric-cutaway` (bawaan) | Satu ruang kerja terbuka dipotong isometrik: dua dinding belakang terlihat, dinding depan disembunyikan. Lantai abu/putih muda, meja putih berkaki gelap dengan partisi, kursi mesh hitam, kabinet kayu oranye, bingkai & papan tulis di dinding, banyak tanaman pot. Cahaya lembut + bayangan ambient. |
| `open-plan-large` | Kantor luas multi-zona: baris meja bersama, ruang rapat berdinding kaca dengan TV/meja panjang, pantry (mesin kopi, kursi bar, kulkas), area lounge (sofa, bean bag, meja kopi), meja resepsionis, lift, jendela besar berlatar kota. Lantai beton + aksen kayu terang. |
| `flat-vector-blue` | Satu stasiun kerja bergaya vektor datar monokrom biru: monitor ganda, lukisan bergaya kota di dinding, lampu meja, tanaman, bayangan panjang lembut, tanpa tekstur. |
| `lowpoly-closeup` | Kamera perspektif dekat meja: karakter chibi berdasi, kursi merah, monitor ganda, tumpukan kertas di baki, lampu meja, gorden jendela, pemandangan taman di luar jendela. Warna cerah, bentuk membulat. |
| `social-2d5` | Ruang sosial hangat bergaya 2.5D: lantai kayu/bata, booth berwarna (kuning/biru/merah), tanaman rambat, kursi lounge berwarna, meja bar, meja biliar, tangga. Avatar dengan name tag dan bilah alat di bawah layar. |
| `game-tycoon` | Simulasi isometrik bergaya game: lantai kayu, partisi kaca, ruang rapat dengan papan tulis, area santai dengan meja pingpong, vending machine, dispenser air, kursi lobi, meja kerja dengan monitor ganda. |

Pengguna boleh mencampur (mis. layout `open-plan-large` + tema `flat-vector-blue`).

### Teknik visual yang menghasilkan tampilan itu
- **Kamera isometrik**: `OrthographicCamera`, azimut 45°, elevasi ±30–35° (isometrik murni 35,264°); zoom lewat `zoom`.
  Preset kamera lain: perspektif dekat (`closeup`), orbit bebas. Transisi antar preset dianimasikan.
- **Cutaway otomatis**: dinding yang menghadap kamera disembunyikan/direndahkan; dinding belakang tetap penuh. Dinding
  kaca memakai material transparan (opacity ±0,25) dengan bingkai gelap.
- **Gaya low-poly yang lembut**: `MeshStandardMaterial`, flat shading atau sudut membulat (rounded box), palet terbatas
  per tema, tanpa tekstur wajib.
- **Cahaya**: hemisphere + directional bersama bayangan lembut (PCFSoft), lampu gantung hangat sebagai aksen, bayangan
  kontak (blob) di bawah perabot dan karakter. Mode siang/malam sebagai tema.
- **Latar jendela**: gradien langit + bangunan/pohon low-poly sederhana di luar jendela (paralaks halus).
- **Performa**: `InstancedMesh` untuk objek berulang (kursi, pot, meja), batas `pixelRatio` 2, render bila perlu saat
  kamera dan karakter diam, target 60 fps dengan 5–30 karakter di perangkat menengah.

## Spesifikasi fitur

### 1. Virtual Office Environment
- **Zona** (lantai berbeda per zona: beton, kayu, karpet, ubin): area kerja terbuka (pod 4–6 meja berpartisi), kantor
  privat, ruang rapat berdinding kaca, pantry/dapur, lounge, ruang permainan (pingpong/biliar), resepsionis/lobi,
  lift/tangga, auditorium/ruang kelas (opsional).
- **Pembatas & penanda zona**: dinding, partisi kaca, garis warna di lantai (mis. kuning = area meja, hijau = ruang
  privat, merah = auditorium) yang bisa ditampilkan/disembunyikan.
- **Elemen bangunan**: pintu (dapat membuka), jendela dengan latar luar, tiang, tirai/gorden.
- **Dekorasi & perabot**: tanaman pot dan rambat, bingkai, papan tulis, rak buku, kabinet, printer, lampu meja, tumpukan
  kertas, TV, dispenser air, vending machine.
- **Data layout** (grid navigasi dan objek ditentukan di sini, bukan di kode):
```js
export default {
  size: [24, 16], cell: 1, wallHeight: 3,
  zones: [
    { id: 'kerja', kind: 'open-plan', rect: [0, 0, 14, 16], floor: 'concrete', outline: 'yellow' },
    { id: 'rapat-1', kind: 'meeting', rect: [14, 0, 24, 6], floor: 'wood', walls: 'glass' },
    { id: 'pantry', kind: 'pantry', rect: [14, 6, 24, 10], floor: 'tile' },
    { id: 'lounge', kind: 'lounge', rect: [14, 10, 24, 16], floor: 'carpet' },
  ],
  objects: [
    { type: 'desk-pod', at: [3, 3], seats: 4 },
    { type: 'meeting-table', at: [19, 3], seats: 8, screen: true },
    { type: 'coffee-machine', at: [16, 7] }, { type: 'sofa', at: [17, 13], rot: 90 },
    { type: 'plant', at: [1, 1] }, { type: 'door', at: [12, 8], rot: 90 },
  ],
}
```
  Agent menerjemahkan keinginan user ("tambah ruang rapat kedua", "lounge lebih besar") menjadi perubahan data ini.

### 2. Interactive Characters
- **Lima karakter bawaan**: Joko, Budi, Sari, Agus, Rina; jumlah dan nama dapat diganti lewat konfigurasi/plugin.
- **Penampilan** (prosedural, orisinal): proporsi chibi/low-poly dari primitif (kepala bulat, badan kapsul); variasi warna
  kulit, gaya & warna rambut, pakaian (kemeja, jas, dasi), aksesori (headset, kacamata).
- **Penanda**: name tag di atas kepala (sprite), lencana status (Online, Away, Busy), cincin sorotan di lantai saat
  dipilih, gelembung chat (mis. "…") dan reaksi emoji yang muncul sementara.
- **Animasi**: idle, berjalan, duduk, mengetik/bekerja, bersantai, minum, berbicara (gestur) saat rapat, melambai.
- **Aktivitas (state)**: `Idle`, `Walking`, `Working`, `Sitting`, `Relaxing`, `Drinking`, `Meeting`, `Break`, `Playing`
  (ruang permainan). Aksi majemuk memakai antrean tugas (mis. `Walking → Sitting → Working`); Stop activity
  membatalkan antrean, karakter berdiri bila sedang duduk, lalu `Idle`.
- **Kartu profil**: nama, status, aktivitas saat ini, dan tombol aksi cepat (emoji, status). Tombol mic/kamera hanya
  mengubah ikon status visual; **tidak** mengakses perangkat media sungguhan.
- **Simulasi lokal opsional**: idle-wander ringan yang bisa dimatikan; tidak pernah mengambil alih karakter yang sedang
  dikendalikan user.

### 3. Interactive Objects
Setiap objek punya `id`, `type`, `affordances` (aktivitas yang ditawarkan), `slots` (titik berdiri/duduk dan arah hadap),
kapasitas, serta efek hover (outline + tooltip).
| Objek | Interaksi |
|---|---|
| Komputer / meja | Berjalan → duduk di kursi → bekerja (layar menampilkan konten animasi) |
| Kursi, bean bag | Berjalan → duduk |
| Sofa, kursi lounge | Berjalan → bersantai |
| Mesin kopi, dispenser, kulkas, vending | Berjalan → mengambil minuman/camilan (`Drinking`) |
| Meja rapat | Berjalan → duduk di slot kosong (`Meeting`), gestur berbicara, TV/papan tulis aktif |
| Papan tulis | Berdiri di depannya; coretan sederhana |
| Meja pingpong / biliar | Berjalan → bermain (`Playing`, animasi sederhana) |
| Pintu, lift | Karakter menuju; pintu membuka lalu menutup |
| Tanaman, dekorasi | Menampilkan info objek |
Objek baru dibuat lewat plugin (lihat "Ekstensi").

### 4. Interactive Controls
**Mouse (Raycaster)**
| Input | Hasil |
|---|---|
| Klik karakter | Pilih, sorot, tampilkan kartu profil |
| Klik dua kali karakter | Opsi aksi karakter |
| Klik lantai kosong | Karakter terpilih berjalan ke sana (interpolasi halus) |
| Klik kanan karakter | Menu: Move, Work, Sit, Relax, Take a break, Drink coffee, Stop activity |
| Klik objek | Aksi sesuai tabel objek |
| Hover | Sorot objek/karakter + tooltip |
| Seret / roda / klik tengah | Geser, zoom, putar kamera |

**Sentuh**: ketuk = klik, tekan lama = klik kanan, satu jari = geser kamera, dua jari = zoom/putar.

**Keyboard** (untuk karakter terpilih)
| Tombol | Aksi |
|---|---|
| W / ↑, A / ←, S / ↓, D / → | Gerak maju / kiri / mundur / kanan |
| E | Interaksi dengan objek terdekat |
| Space | Toggle aktivitas |
| Tab | Karakter berikutnya |
| Esc | Batalkan pilihan / tutup menu |
| 1–5 | Pilih karakter ke-N |
| F | Layar penuh |
| C | Ganti preset kamera |
| N | Tampilkan/sembunyikan name tag |

Pemetaan dapat diganti di konfigurasi. Listener dipasang pada container (atau `document` bila `globalKeys: true`) dan
diabaikan saat fokus ada di `input`/`textarea`/`select`/`contenteditable` atau saat Ctrl/Alt/Meta ditekan.

**Antarmuka bawaan** (`ui: false` untuk headless; aplikasi induk boleh memakai UI sendiri lewat API publik): bilah atas
(judul, Settings, Fullscreen, Reset), bilah alat bawah (daftar karakter, emoji/gelembung, interaksi, kamera, pengaturan),
panel karakter, kontrol kamera (zoom, rotasi, geser, reset), menu konteks. Panel membulat, semi-transparan gelap, kecil,
dan tidak menutupi area 3D penting; responsif.

**Pathfinding**: grid navigasi + A* yang menghindari furnitur dan dinding; pintu menjadi sel lewat; tujuan terblokir →
sel bebas terdekat; karakter saling menghindari secara sederhana.

## Struktur hasil
```
virtual-office/
├── core/                      # TANPA framework & TANPA server
│   ├── index.js               # createOffice(container, options) → instance
│   ├── SceneManager.js        # scene, kamera (isometrik/perspektif), cahaya, cutaway, loop render
│   ├── EnvironmentBuilder.js  # membangun zona, dinding, lantai, jendela dari data layout
│   ├── ObjectManager.js       # objek interaktif, slot, grid navigasi
│   ├── CharacterManager.js    # karakter, penampilan, name tag, status, gelembung
│   ├── MovementController.js  # pathfinding, interpolasi, antrean tugas
│   ├── AnimationManager.js    # animasi prosedural per state
│   ├── InteractionManager.js  # Raycaster, klik, hover, sentuh
│   ├── KeyboardController.js
│   ├── UIManager.js
│   ├── StateManager.js
│   ├── EventBus.js
│   └── PluginRegistry.js
├── presets/                   # isometric-cutaway.js, open-plan-large.js, … (tema + layout + kamera)
├── storage/                   # StorageAdapter.js, memory.js, local.js, … (adapter database bila diminta)
├── adapters/                  # satu pembungkus sesuai framework: react | vue | svelte | angular | web-component
├── plugins/                   # ekstensi lokal user
├── virtual-office.config.js   # preset, layout, karakter, tema, storage, shortcut, plugin
├── style.css
└── README.md
```

## API publik
```js
import { createOffice } from './virtual-office/core'
import config from './virtual-office/virtual-office.config'

const office = createOffice(containerEl, config)   // mount; tidak membuka port/koneksi apa pun
office.select('budi'); office.do('budi', 'work', { target: 'komputer-2' })
office.setPreset('open-plan-large'); office.setCamera('closeup')
office.on('activity:change', ({ id, from, to }) => {})
office.destroy()                                   // lepas listener, hentikan loop, dispose three.js
```
Wajib ada: `select`, `do`, `moveTo`, `stop`, `say` (gelembung/emoji), `setStatus`, `setPreset`, `setCamera`, `reset`,
`getState`, `setState`, `on/off`, `use(plugin)`, `destroy`. `createOffice` harus aman dipanggil/dibersihkan berulang
(hot reload, StrictMode, navigasi SPA) tanpa kebocoran memori, listener ganda, atau konteks WebGL tertinggal; aman untuk
SSR (tidak menyentuh `window`/`document` saat impor).

## Ekstensi (plugin)
Plugin adalah fungsi `(api) => void`, didaftarkan lewat `office.use(plugin)` atau `config.plugins`.
```js
export default (api) => {
  api.registerObject({ type: 'printer', build: (THREE) => /* Mesh */, affordances: ['Working'], slots: [{ offset: [0, 1] }] })
  api.registerActivity({ id: 'Printing', animation: 'working', duration: 4000 })
  api.registerCharacter({ id: 'dewi', name: 'Dewi', hair: 'bun', color: '#e07a5f' })
  api.registerTheme({ id: 'malam', background: '#0b1020', ambient: 0.3 })
  api.registerZone({ kind: 'game-room', floor: 'wood' })
}
```
Kebutuhan yang bisa diselesaikan dengan plugin atau data layout tidak boleh dikerjakan dengan mengubah inti.

## Database opsional
Bawaan `memory`/`local`. Semua penyimpanan lewat kontrak:
```js
// StorageAdapter
{ load(): Promise<State|null>, save(state: State): Promise<void>,
  subscribe?(cb: (state: State) => void): () => void,   // opsional: sinkron antar klien
  reset(): Promise<void> }
```
- Jenis yang dapat dihasilkan: `local`, `indexeddb` (offline), `rest` (endpoint milik user), `supabase`, `sql` (lewat
  endpoint/ORM milik proyek, mis. Prisma/Drizzle).
- Browser **tidak boleh** memegang kredensial database privat. Untuk SQL/Postgres/MySQL, buat adapter `rest` yang memanggil
  route backend proyek (dan, bila diminta, contoh route-nya). URL/kunci publik dibaca dari environment variable proyek,
  tidak pernah ditulis keras di kode.
- Simpan: posisi karakter, aktivitas, status, preferensi/pengaturan, preset & layout aktif. Skema contoh:
  `characters(id, name, x, z, activity, status, updated_at)`, `settings(key, value)`, `layouts(id, data)`; objek
  berstatus: `object_states(id, state)`.
- `save` di-debounce (±500 ms) dan hanya saat state berubah; konflik memakai *last-write-wins* kecuali diminta lain.
  Kegagalan koneksi tidak boleh merusak simulasi: jatuh ke memori, tampilkan peringatan ringan, coba lagi.
- Tanyakan dulu bila jenis database, skema yang ada, atau lokasi kredensial belum jelas; jangan menebak.

## Aturan
- Produk tidak boleh berisi: integrasi AI/agent, pemantauan sesi atau aktivitas pengembangan, penugasan karakter otomatis
  dari sumber eksternal, API AI eksternal, tunnel/URL publik, autostart, atau skrip server bawaan.
- Jangan membuka server/port/koneksi jaringan atas inisiatif sendiri. Pemasangan dependensi dan build hanya lewat perintah
  standar proyek dan setelah dijelaskan.
- Tulis hanya ke direktori target; perubahan lain yang perlu (mis. menambah `three` ke `package.json`, mengimpor
  komponen) disebutkan secara eksplisit.
- Hormati gaya proyek (TypeScript vs JS, ESM/CJS, penamaan, linter); jangan memaksakan framework atau bundler baru.
- Jangan menyalin aset, merek, logo, atau karakter yang dilindungi; semua dibuat orisinal atau placeholder.
- Kode inti harus berjalan offline, tanpa autentikasi/layanan eksternal. Pesan galat harus jelas (WebGL tidak tersedia,
  `three` belum terpasang, adapter gagal terhubung).

## Verifikasi
Jalankan build/dev proyek, buka halaman, pastikan konsol bebas galat, lalu uji:
1. **Tampilan**: cutaway terlihat benar (dinding depan tersembunyi), zona dibedakan oleh lantai/penanda, minimal 8 jenis
   objek tampil, ada tanaman dan dekorasi, bayangan lembut, name tag terbaca, nuansa sesuai preset terpilih. Bila ada
   alat tangkapan layar, ambil gambar dan bandingkan dengan "Target tampilan akhir".
2. Lima karakter tampil; klik memilih dan menyorot; 1–5 dan Tab berpindah; kartu profil muncul.
3. Klik lantai → berjalan tanpa menembus furnitur/dinding; komputer → duduk → bekerja; sofa, kopi, meja rapat, pintu,
   papan tulis, area permainan berfungsi.
4. Klik kanan menampilkan 7 aksi dan semuanya bekerja; Stop activity kembali ke `Idle`.
5. W/A/S/D, E, Space, Esc, F, C, N bekerja; tidak aktif saat mengetik di input aplikasi induk; sentuh berfungsi.
6. Ganti preset dan kamera berjalan mulus; `destroy()` dan mount ulang tidak menggandakan listener atau konteks WebGL;
   impor aman di SSR.
7. Plugin contoh terdaftar dan tampil; storage terpilih memuat, menyimpan, dan mereset state; saat adapter gagal,
   simulasi tetap berjalan.
8. Performa mendekati 60 fps pada jumlah karakter target; tidak ada permintaan jaringan selain yang diminta adapter database.
