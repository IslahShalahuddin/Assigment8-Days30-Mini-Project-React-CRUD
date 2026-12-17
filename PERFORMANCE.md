# Web Performance in Front End
## DibiTech

### 1. Project Information
- Project: DibiTech 
- Framework: React + Vite
- Device: Desktop
- Initial Commit: e47138f [Hash commit Feat: Remove meta description and robots tags]
- Final Commit: 8caa39c [Hash commit Feat: Update 4 PERFORMANCE.md ]

### 2. Baseline Audit (Before)

| Run       | LCP   | CLS   | TBT   |
| Before1   | 1.1s  | 0.117 | 20ms  |
| Before2   | 1.1s  | 0.117 | 20ms  |
| Before3   | 1.1s  | 0.117 | 0ms   |
| Median    | 1.1s  | 0.117 | 20ms  |

Audit Evidence:
- [Before1](public/Before1.png)
- [Before2](public/Before2.png)
- [Before3](public/Before3.png)

### 3. Problem Analysis
- Problem found: Gambar produk belum menggunakan teknik lazy loading dan asynchronous decoding.
- Evidence from DevTools:  Pemeriksaan kode sebelum optimasi menunjukkan elemen gambar produk belum menggunakan atribut loading="lazy" dan decoding="async".
- Root cause: Gambar produk berpotensi dimuat lebih awal meskipun belum terlihat di layar, sehingga pemuatan gambar belum optimal.
- Target: Mengoptimalkan pemuatan gambar produk. 
- Metrics monitored: LCP, CLS, dan TBT.

### 4. Optimization Implementation
- File changed:
  - index.html
  - src/components/ProductCard.jsx
  - src/pages/Login.jsx
  - src/pages/ProductDetail.jsx
  - public/robots.txt

- Code changes:
  - Menambahkan lazy loading dan decoding asinkron pada gambar produk.
  - Menambahkan atribut htmlFor dan id untuk menghubungkan label dengan input.
  - Menambahkan judul halaman dinamis berdasarkan detail produk.
  - Menambahkan file robots.txt untuk memberikan aturan akses kepada crawler mesin pencari.
- Reason for optimization:
  - Mendukung tampilan responsif, Mengoptimalkan pemuatan gambar, meningkatkan aksesibilitas, dan memberikan judul halaman yang relevan untuk SEO.
- Commit / Diff: [https://github.com/IslahShalahuddin/Assigment8-Days30-Mini-Project-React-CRUD/compare/e47138f...live-coding-selesai]

### 5. After Optimization

| Run      | LCP | CLS  | TBT |
| After1   | 1.1s| 0.117| 0ms |
| After2   | 1.1s| 0.117| 0ms |
| After3   | 1.1s| 0.117| 0ms |
| Median   | 1.1s| 0.117| 0ms |

Audit Evidence:
- [After1](public/After1.png)
- [After2](public/After2.png)
- [After3](public/After3.png)

### 6. Before vs After

| Metric| Before| After | Difference      |
| LCP   | 1.1s  | 1.1s  | 0s (tetap)      |
| CLS   | 0.117 | 0.117 | 0 (tetap)       |
| TBT   | 20ms  | 0ms   | -20ms (membaik) |

### 7. Functional Testing
- User flow tested: Melihat daftar produk, membuka halaman detail produk, dan melakukan login.
- Result: Seluruh fitur yang diuji berjalan sesuai harapan.

### 8. Accessibility Testing
- Check performed: Memeriksa hubungan label dan input pada formulir login serta menjalankan audit Accessibility menggunakan Lighthouse.
- Result: Label formulir login telah terhubung dengan input yang sesuai. Skor Accessibility Lighthouse: 95.

### 9. SEO Testing
- Check performed: 
  - Menjalankan audit SEO menggunakan Lighthouse.
  - Memeriksa judul halaman pada halaman utama dan halaman detail produk.
  - Memeriksa validitas file robots.txt.
- Result: 
  - Menambahkan dynamic page title pada ProductDetail.jsx agar judul halaman menyesuaikan nama produk.
  - Menambahkan file public/robots.txt dengan aturan User-agent: * dan Allow: /.
  - Memperbaiki masalah robots.txt yang ditemukan pada audit Lighthouse awal.
  - Skor SEO Lighthouse setelah optimasi: 92.

### 10. Reproduction Steps
1. Buka website DibiTech yang sudah di-deploy melalui Netlify.
2. Buka Chrome DevTools dengan menekan F12.
3. Pilih tab Lighthouse.
4. Pilih kategori Performance, Accessibility, dan SEO.
5. Pilih mode Desktop.
6. Klik Analyze page load.
7. Catat hasil audit Performance, Accessibility, dan SEO.
8. Bandingkan hasil audit After dengan hasil Before yang telah didokumentasikan pada PERFORMANCE.md.