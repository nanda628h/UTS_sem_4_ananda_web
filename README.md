# 🚀 WebSocket Echo Server

**Eksperimen Real-Time Communication dengan WebSocket**

Halo! Repo ini berisi proyek sederhana yang saya buat untuk memahami dan mendemonstrasikan cara kerja **WebSocket**. 

Daripada pakai HTTP polling yang lambat dan boros, saya mencoba langsung membuat echo server menggunakan pure WebSocket. Hasilnya cukup menarik — pesan bisa dikirim dan diterima secara instan tanpa harus refresh halaman.

Proyek ini juga saya gunakan sebagai bahan eksperimen untuk artikel saya tentang WebSocket.

## Apa yang Bisa Dilakukan di Sini?

- Kirim pesan dari browser ke server
- Server langsung meng-echo balik pesan tersebut
- Bisa dibuka di banyak tab sekaligus (real-time banget)
- Cocok buat starting point kalau mau bikin chat app sederhana

## screenshot program 
<img width="1919" height="1079" alt="Screenshot 2026-04-22 094247" src="https://github.com/user-attachments/assets/8518d005-18f0-4c95-a353-37b0787ce023" />
<img width="1919" height="1013" alt="Screenshot 2026-04-22 093807" src="https://github.com/user-attachments/assets/5bb1b906-63ee-4e7c-a8aa-e5514958afc7" />
<img width="1919" height="993" alt="Screenshot 2026-04-22 093828" src="https://github.com/user-attachments/assets/b6ad9f77-fe22-44b3-a0a6-c067a3eb627f" />



https://github.com/user-attachments/assets/4f5e4638-abd6-4d15-ad82-de230a28148d





## 🛠️ Tech Stack

- **Backend**: Node.js + `ws` (pure WebSocket, bukan Socket.IO)
- **Frontend**: HTML + Vanilla JavaScript
- **Tujuan**: Belajar WebSocket dari nol tanpa framework berat

## 🚀 Cara Menjalankan

### Langkah 1: Clone repo
```bash
git clone https://github.com/username-kamu/websocket-echo-server.git
cd websocket-echo-server
```
### Langkah 2: Install dependencies
npm install
### Langkah 3: Jalankan server
node server.js
Server akan jalan di ws://localhost:8080

### Langkah 4: Buka client
Buka file index.html pakai Live Server di VS Code (atau double click langsung).
Sekarang ketik pesan apa saja, klik Kirim, dan lihat server langsung balas secara real-time!
Tips: Coba buka 2 atau 3 tab browser sekaligus. Seru kok.

### 📂 Struktur Folder
websocket-echo-server/
├── server.js          # Logika WebSocket server
├── index.html         # Tampilan client sederhana
├── package.json
└── README.md
### ⚠️ Penting: Keamanan
Proyek ini hanya untuk latihan dan development di localhost.
Kalau mau dipakai di production, harus ditambah:

wss:// (WebSocket Secure)
Validasi Origin
Sistem autentikasi
Rate limiting
### 📚 Referensi

RFC 6455 – The WebSocket Protocol
MDN Web Docs – WebSocket
Library ws untuk Node.js


Dibuat dengan ❤️ sebagai bagian dari pembelajaran WebSocket
Kalau kamu juga lagi belajar WebSocket atau punya ide improvement, silakan buka Issue atau Pull Request. Senang kalau repo ini bisa membantu orang lain!
Terima kasih sudah mampir ✌️
