Front-End Capstone B-05 2026

## 📂 Struktur Proyek

```
capstone-fe/
├── public/                       # Aset gambar dan font
│   ├── fonts/
│   │   └── Butler-Regular.woff2  # Berkas font
│   ├── Butler-Regular.woff2      # Berkas font pada direktori public
│   ├── login1.jpg                # Gambar slideshow login pertama
│   ├── login2.jpg                # Gambar slideshow login kedua
│   ├── login3.jpg                # Gambar slideshow login ketiga
│   └── logo-capstone.png         # Logo proyek capstone
│
├── src/
│   ├── main.jsx                 # Titik awal aplikasi React
│   ├── PortalApp.jsx            # Sesi, navigasi, kelola kamera dan akun
│   ├── App.jsx                  # Dashboard pemantauan dan kendali portal
│   ├── login.jsx                # Halaman login dan autentikasi
│   ├── AccessRequest.jsx        # Pengajuan akun melalui Hubungi Admin
│   ├── LiveFeed.jsx             # Penayangan stream kamera MJPEG
│   │
│   ├── api.js                   # Permintaan API, token, dan respons
│   ├── access.js                # Aturan navigasi dan label kendaraan
│   ├── dashboardData.js         # Pengolahan data deteksi dan statistik
│   ├── useDashboard.js          # Hook data, frame kamera, dan kendali portal
│   ├── mjpeg.js                 # Pembacaan frame JPEG dari stream MJPEG
│   │
│   ├── dash.css                 # Tata letak dan tampilan dashboard
│   ├── login.css                # Tampilan halaman login
│   ├── management.css           # Tampilan kelola kamera dan akun
│   ├── profile.css              # Tampilan menu profil
│   ├── smooth.css               # Animasi dan penyempurnaan tampilan
│   └── styles.css               # Pengaturan gaya dasar aplikasi
│
├── tests/
│   ├── access.test.js           # Pengujian aturan akses
│   ├── api.test.js              # Pengujian modul komunikasi API
│   ├── dashboardData.test.js    # Pengujian pengolahan data dashboard
│   └── mjpeg.test.js            # Pengujian pembacaan frame MJPEG
│
├── tools/
│   └── create-admin.js          # Skrip pembuatan admin; dijalankan di backend
│
├── index.html                   # Dokumen HTML utama
├── package.json                 # Dependensi dan perintah npm
├── package-lock.json            # Penguncian versi dependensi
└── vite.config.js               # Konfigurasi Vite dan plugin React
```
