___
<h1 align="center">Auto Read Story WhatsApp</h1>

<p align="center">
  <img src="https://pomf2.lain.la/f/tjwpce10.jpg" alt="contoh1">
</p>

___
### PANEL

- Jalankan command dibawah ini di terminal 


```
$ git clone --single-branch --branch js https://github.com/Onichaa/readsw.git
$ cd readsw
$ npm i
$ npm start
```

___
### VPS

- Jalankan command dibawah ini di terminal 


```
$ git clone --single-branch --branch js https://github.com/Onichaa/readsw.git
$ cd readsw
$ npm i
$ npm start
```

___
### NOTE

- Login memakai pairing code
```
$ node index.js --pairing-code
```

- Login memakai QR
```
$ node index.js atau bisa juga npm start
```

- Agar 24 jam di VPS/LINUX
  
```
$ cd readsw
$ pm2 start index.js --attach
```

___
### KERAHASIAAN & CREDENTIALS (PENTING)

- Jangan pernah menyimpan file berisi kredensial nyata (mis. sesi/creds.json) di repo publik.
- Contoh file kredensial disediakan sebagai template: `sesi/creds.example.json` (tanpa data sensitif).
- Cara pakai: salin `sesi/creds.example.json` menjadi `sesi/creds.json` dan isi nilainya secara lokal di mesin Anda. Jangan commit file `sesi/creds.json`.

Revoke token GitHub yang pernah Anda publikasikan:

1. Buka https://github.com/settings/tokens
2. Revoke (hapus) token yang sudah terekspos
3. Buat token baru jika perlu, dan gunakan `gh auth login` untuk autentikasi interaktif.
