BAL BALAN DESA – PROJECT BY MAS ROFIQ
PROJECT ANDROID + MULTIPLAYER

Project Android Studio pembungkus WebView untuk game HTML Bal Balan Desa.
Game memuat Three.js dari CDN, sehingga perlu internet.

CARA MEMBUAT APK:
1. Ekstrak ZIP ini.
2. Buka folder BalBalanDesa_Android di Android Studio.
3. Tunggu Gradle Sync.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug ada di app/build/outputs/apk/debug/app-debug.apk.

MULTIPLAYER ONLINE 1 VS 1:
- Source server ada di folder BalBalanDesa_Server.
- Server harus di-deploy ke hosting Node.js publik yang mendukung WebSocket/WSS.
- Baca BalBalanDesa_Server/README_SERVER_ID.txt untuk langkah deploy.
- Setelah server aktif, buka game > MULTIPLAYER ONLINE.
- Isi URL WSS yang diberikan hosting.
- Pemain pertama kosongkan kode room dan buat room; pemain kedua masukkan kode tersebut.
- Host menjalankan simulasi bola/timer/skor, pemain kedua mengirim input dan aksi melalui WebSocket.

PENTING:
ZIP ini berisi aplikasi dan source server, bukan server publik yang sudah online. Belum ada URL WSS permanen karena hosting harus dibuat dan diaktifkan pada akun/server milik pengguna. Tanpa deploy server, koneksi antar-HP melalui internet belum dapat berjalan.

Batas prototipe: 2 pemain per room, relay WebSocket, belum ada anti-cheat penuh atau matchmaking publik.

Nama tampilan aplikasi: Bal Balan Desa - Project by Mas Rofiq.

DUKUNGAN GAMEPAD:
Game mendeteksi controller Bluetooth/USB melalui Gamepad API pada WebView/browser yang mendukungnya.
Pemetaan standar controller:
- Analog kiri / D-pad: bergerak
- A / Cross: oper
- B / Circle: tendang
- Y / Triangle: jurus super
- X / Square: ganti pemain
- LB / L1 atau trigger kiri: sprint
- RB / R1: oper cepat
- Start / Options: pause
Catatan: dukungan tombol dapat berbeda menurut merek controller dan versi Android System WebView. Hubungkan controller ke Android melalui Bluetooth/USB sebelum membuka game.

KARAKTER KHUSUS: Rofiq ditambahkan sebagai pemain utama tim pengguna (nama tampil di atas karakter: ROFIQ).

BUILD APK DENGAN GITHUB ACTIONS (BISA DARI HP):
1. Buat repository GitHub baru dan upload semua isi ZIP project ini.
2. Buka tab Actions pada repository dan izinkan Actions jika diminta.
3. Pilih workflow "Build Bal Balan Desa APK", lalu tekan Run workflow.
4. Tunggu sampai workflow hijau/berhasil.
5. Buka hasil run dan unduh artifact "Bal-Balan-Desa-Mas-Rofiq-debug-apk".
6. Ekstrak ZIP artifact untuk memperoleh app-debug.apk.
7. APK ini adalah debug APK untuk uji coba, bukan rilis Play Store.
