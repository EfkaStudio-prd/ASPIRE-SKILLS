# ASPIRE-SKILLS | Knowledge agent Efka Studio

Snapshot skill Aspire milik Dwi dari ClickUp, diekspor 7 Desember 2026 (WIB). Basis Learn 30 November 2026, dengan pembaruan skill sampai 2 Desember yang merujuk DXF Clean. Dokumen ini menjelaskan hasil Learn, bukan instalasi Aspire, bukti uji mesin, atau lisensi baru untuk karya Vectric. Edisi publik: tautan internal ClickUp telah dihapus, termasuk dari arsip bertingkat; rujukan publik dan atribusi sumber dipertahankan.

## Titik masuk

1. Mulai di [SKILL.md](SKILL.md): alur kerja, versi Aspire 10.514, satuan mm, dan batas validasi.
2. Gunakan [Tutorial Finder](ASPIRE-TUTORIAL-FINDER.md) dan [Version Map](ASPIRE-VERSION-MAP.md) sebelum memakai fitur dari tutorial versi baru. Ada sepuluh sub-skill; pilih berkas `ASPIRE-*.md` sesuai kebutuhan.
3. Untuk mesin pencari/agent, baca [katalog JSONL](aspire_catalog.jsonl): `key`, `version`, `area`, `title`, `evidence`, `placeholder`, `zip_step`, dan tautan sumber. Untuk manusia, gunakan [workbook](Aspire_Tutorial_Catalog.xlsx).
4. Ekstrak [paket tutorial](Aspire_Tutorial_Steps.zip). Buka `Aspire_Tutorial_Steps/INDEX.md`; `zip_step` relatif terhadap folder `Aspire_Tutorial_Steps/`. Data, playbook, referensi, brief, dan riwayat Learn juga ada di arsip ini. `REF_01` sampai `REF_08` di tingkat atas bisa dibaca tanpa unzip.
5. [DEG Generator R1.1](DEG_Generator_R1_1.zip) memuat generator, gadget, contoh, dan kupon kalibrasi. Tidak ada gadget yang dipasang dan tidak ada program CNC yang dijalankan sebagai bagian dari ekspor. Jangan jadikan contoh sebagai preset produksi. Konfirmasi kontroler, post, penahanan benda kerja, simulasi, dan uji bengkel sebelum pemakaian aktual.

## Cakupan yang dicek

- 24 berkas sumber: 1 skill utama, 10 sub-skill, 13 lampiran. Kedua ZIP tersedia; bagian yang memuat tautan internal disanitasi.
- 242 baris katalog: 236 tutorial berisi catatan; 6 entri placeholder tidak tersedia, tidak dihitung sebagai tutorial yang dipelajari. Bukti sumber: 18 ditonton (2 sebagian menurut skill), 67 berbasis transkrip, 151 berbasis deskripsi/bookmark. Label dipertahankan sesuai sumber.
- Semua 242 rujukan `zip_step` cocok dengan berkas di ZIP. Total isi ZIP tutorial: 297 berkas; ZIP generator: 25 berkas. Keduanya lolos cek CRC. Ini pemeriksaan arsip, bukan verifikasi setiap prosedur di Aspire.
- [SHA256SUMS.txt](SHA256SUMS.txt) mencakup 24 berkas sumber versi publik dan README ini. Cek dari direktori repo dengan `sha256sum -c SHA256SUMS.txt` jika perintah tersebut tersedia.

## Asal dan batas penggunaan

Lihat [SOURCES.txt](SOURCES.txt) untuk atribusi Vectric dan lisensi pihak ketiga. Paket ini berisi hasil Learn, tautan, dan materi bengkel di skill; bukan koleksi video asli, manual Vectric lengkap, atau installer. Rujukan ke skill ClickUp lain tidak menyertakan skill eksternal tersebut. Angka demo tutorial bukan setelan TPM 1325 yang sudah teruji.
