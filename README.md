# Umrah DIY

Web app perancang umrah sendiri, dengan log masuk dan pangkalan data Google Sheet.

| Fail | Letak di mana |
|---|---|
| `index.html`, `logo.png`, `favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `manifest.webmanifest` | GitHub |
| `Code.gs` | Google Apps Script sahaja |

## Langkah 1: Pangkalan data

1. Buka Google Sheet dengan akaun pemiliknya. Pilih **Share > General access > Restricted**. App sengaja dikunci selagi Sheet terbuka kepada umum.
2. Pilih **Extensions > Apps Script**. Padam kod sedia ada, tampal semua isi `Code.gs`, dan simpan.
3. Pilih fungsi `sediakan`, tekan **Run**, dan beri kebenaran (Sheet, hantar e-mel, sambungan luar).
4. Tekan **Deploy > New deployment > Web app**. Tetapkan *Execute as: Me* dan *Who has access: Anyone*.
5. Salin URL yang berakhir dengan `/exec`.

## Langkah 2: Sambungkan app

Dalam `index.html`, cari `API_URL` dan tampal URL tadi di antara tanda petikan:

```js
const API_URL = 'https://script.google.com/macros/s/.../exec';
```

## Langkah 3: GitHub

1. Cipta repositori **Public**, contohnya `umrah-diy`.
2. **Add file > Upload files**: muat naik semua fail GitHub dalam jadual di atas, terus di aras utama.
3. **Settings > Pages**: pilih *Deploy from a branch*, cabang `main`, folder `/ (root)`, dan simpan.
4. App terbuka di `https://NAMA-ANDA.github.io/umrah-diy/`.

## Pasang di skrin utama

- iPhone: buka dalam Safari, tekan **Share > Add to Home Screen**.
- Android: buka dalam Chrome, tekan menu **⋮ > Add to Home screen**.

## Keselamatan

- Kata laluan tidak disimpan. Sheet hanya menyimpan cincangan bergaram.
- Maklumat pasport, visa, insurans dan waris disulitkan. Kuncinya, `RAHSIA`, berada dalam Script Properties. Jangan padam projek Apps Script atau kunci ini; tanpanya data tidak boleh dibaca dan semua kata laluan perlu ditetapkan semula.
- Sesiapa yang boleh mengedit Sheet juga boleh membuka Apps Script dan kuncinya. Hadkan akses kepada pemilik.
- Kod pelan ialah jemputan. Kongsi dengan ahli kumpulan sahaja.
- Akaun Gmail biasa boleh menghantar kira-kira 100 e-mel sehari, jadi pendaftaran dan tetapan semula kata laluan dihadkan pada jumlah itu.

## Mengemas kini Code.gs

**Deploy > Manage deployments > Edit > New version**. URL kekal sama.
