# DEBUG REPORT – Bug PPN 10%

## Deskripsi Bug
Ditemukan kenaikan harga akhir sebesar 10% setelah diskon diterapkan.
Bug diduga berasal dari perhitungan tambahan yang tidak diinginkan.

## Langkah Debugging (pdb)

1. Aktifkan debugger pada fungsi hitung_diskon:
   pdb.set_trace()

2. Jalankan program:
   python diskon_service.py

3. Telusuri eksekusi dengan perintah:
   n

4. Periksa nilai variabel:
   p harga_awal
   p jumlah_diskon
   p harga_setelah_diskon
   p ppn
   p harga_akhir

## Temuan
Nilai `ppn` bernilai 10% dari harga_setelah_diskon dan ditambahkan ke harga akhir.
Ini membuktikan bahwa PPN dihitung meskipun tidak diminta dalam spesifikasi.

## Kesimpulan
Bug terjadi karena adanya perhitungan PPN 10% yang tidak disengaja.
Solusi: Menghapus perhitungan dan penambahan variabel `ppn`.
