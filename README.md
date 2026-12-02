# WOLIO HERITAGE AR — Digital Reconstruction of Benteng Keraton Buton

Aplikasi WebAR edukasi cagar budaya berbasis **A-Frame + AR.js + Three.js PBR** dengan aset model 3D berformat **glTF Binary (`.glb`)** dan sistem **Dual Historical Mode**.

## Struktur Proyek Modular
```
wolio-heritage-ar/
├── index.html                    # Antarmuka utama & viewport WebAR
├── css/
│   └── style.css                 # Museum-grade Glassmorphic UI & Dual-Mode HUD
├── js/
│   ├── heritage-data.js          # Basis data sejarah, fakta dokumentasi, & batasan interpretasi
│   ├── architecture-builder.js   # Mesin rekonstruksi 3D bervolume, PBR textures, & GLB loader
│   └── app.js                    # Kontroler WebAR, Dual Historical Mode, Audio TTS, & Mode Uji
├── assets/
│   ├── hiro.png                  # Marker Hiro untuk pelacakan kamera
│   └── models/
│       ├── badili.glb            # Model 3D Meriam Kesultanan (laras bubut + pedati roda kayu)
│       ├── batu_popaua.glb       # Model 3D Situs Batu Popaua (batu karang berlubang)
│       └── wall_segment.glb      # Modul dinding batu kapur individual ber-bevel
└── docs/
    ├── PENGUJIAN.md              # Lembar uji performa, FPS, dan akurasi deteksi
    └── PRESENTASI.md             # Kerangka presentasi proyek
```

## Fitur Utama
1. **Dual Historical Mode (`Kondisi Sekarang` vs `Masa Kesultanan`)**:
   - **Present-Day Mode**: Menampilkan kondisi kawasan benteng masa kini beserta permukiman warga dan struktur pelestarian berdasarkan dokumentasi foto udara ANTARA Foto (21 Desember 2022) dan BPCB.
   - **Historical Mode**: Rekonstruksi interpretatif masa Kesultanan Buton dengan rumah panggung tradisional Wolio (*Banua Tada*), balai pos pengamat kayu di atas *Lawa*, serta kibaran bendera *Kasulana Tombi*.
2. **Rekonstruksi Arsitektur 3D Bervolume**:
   - **Dinding Benteng**: Pondasi berundak (*plinth*), tekstur *bump & albedo* batu kapur kering tanpa semen, blok batu 3D menonjol (*relief masonry*), dan *parapet*.
   - **Lawa (12 Gerbang)**: Bukaan lorong tembus pandang dengan batu sudut (*quoins*), ambang kayu/batu, dan daun pintu kayu jati terbuka.
   - **Baluara (16 Bastion) & Godo**: Bastion poligonal bersudut yang menjorok keluar dari dinding lengkap dengan pelataran emplasemen, parapet keliling, dan *godo* (gudang mesiu/peluru).
   - **Badili (`.glb`)**: Aset 3D meriam dengan profil laras ber-astragal, pedati kayu bertingkat, dan empat roda kayu.
   - **Masjid Agung Keraton Wolio (*Masigi Ogena*)**: Denah proporsional 20,6 × 19,4 m, serambi timur, mihrab barat, atap limasan tumpang dua, mustaka, dan tiang bendera *Kasulana Tombi* di sisi utara.
3. **Transparansi Riset & Epistemologi**:
   - Setiap titik informasi mencantumkan label status (**Fakta Dokumentasi** vs **Rekonstruksi Interpretatif**), batasan rekonstruksi, dan sumber rujukan resmi.
