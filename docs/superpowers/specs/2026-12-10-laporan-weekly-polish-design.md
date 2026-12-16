# Desain Revisi Laporan Mingguan SI-PKL

## Tujuan

Merapikan laporan mingguan yang sudah terisi agar gambar dan caption terbaca serta bukti yang tidak tersedia tidak disamarkan sebagai bukti nyata.

## Cakupan

- Revisi laporan Minggu 1–4, laporan Minggu 5–6 yang terisi, laporan Minggu 7–10, serta versi gabungan Minggu 7–8 dan 9–10.
- Pertahankan semua file laporan dan isi faktualnya; jangan menghapus atau menggabungkan versi.
- Jangan mengubah template kosong atau dokumen pendukung UAT, user guide, dan slide.
- Gunakan screenshot yang sudah ada dan tangkap screenshot aplikasi SI-PKL lokal hanya untuk tampilan aplikasi yang dapat diverifikasi.
- Jangan membuat bukti untuk konfigurasi cPanel, hasil UAT pengguna nyata, atau keluaran lain yang tidak dapat diverifikasi.
- Jangan menimpa atau menghapus aset screenshot sumber saat melakukan capture baru.

## Desain revisi

1. Pertahankan narasi, struktur, tabel, dan klaim yang sudah ada kecuali instruksi generator atau placeholder bukti yang perlu dibersihkan.
2. Skala setiap gambar secara proporsional hingga maksimal 5,8 inci lebar dan 6,8 inci tinggi. Pusatkan gambar, letakkan caption tepat di bawahnya, dan jaga keduanya agar tidak terpisah antarhalaman.
3. Rapikan caption dan nomor gambar secara berurutan per laporan. Perbarui rujukan di dalam teks hanya jika caption yang dirujuk memang ikut berubah.
4. Hapus instruksi internal seperti “Lampirkan bukti aktual” dan placeholder path gambar yang gagal. Jika bukti spesifik tidak tersedia, tulis penanda singkat “Bukti belum tersedia” tanpa mengklaim bahwa bukti tersebut sudah ada.
5. Pertahankan versi mingguan dan gabungan yang sudah ada. Screenshot tambahan pada laporan gabungan ditempatkan di bagian bukti, bukan menggantikan narasi laporan.

## Batas integritas bukti

Screenshot baru harus berasal dari aplikasi SI-PKL lokal yang benar-benar berjalan dan hanya merekam layar yang dapat diverifikasi. Screenshot aplikasi tidak boleh digunakan sebagai pengganti bukti konfigurasi cPanel, hasil pengujian dengan pengguna nyata, user guide, atau slide presentasi. Bukti jenis tersebut tetap ditandai belum tersedia sampai sumber aslinya ditemukan atau diberikan.

Script capture yang tersedia membuka Flutter di `http://127.0.0.1:8080`, sedangkan konfigurasi API aplikasi saat ini menggunakan mode online dan URL backend production secara default. Karena itu, screenshot tersebut membuktikan tampilan Flutter lokal yang terhubung ke API production, bukan UI yang diambil dari situs production. Caption harus menyatakan lingkungan yang benar. Jangan menjalankan `ambil_screenshot.py` karena script itu menghapus PNG lama di folder bukti; capture baru harus menggunakan output unik dan tidak mengubah aset sumber.

## Validasi

- Buka ulang setiap DOCX dengan parser Word yang tersedia dan pastikan seluruh gambar serta tabel tetap terbaca.
- Pastikan semua gambar memenuhi batas ukuran 5,8 × 6,8 inci dan caption berada setelah gambar.
- Pastikan tidak ada placeholder path yang gagal atau instruksi generator yang tertinggal.
- Pastikan nomor caption berurutan dan referensi dalam teks yang terdampak tetap konsisten.
- Pastikan setiap screenshot baru cocok dengan keterangan dan tidak mengubah data aplikasi.
