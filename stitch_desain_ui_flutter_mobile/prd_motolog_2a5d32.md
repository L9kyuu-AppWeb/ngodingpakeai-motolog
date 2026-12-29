# Product Requirements Document (PRD) — MotoLog

| Atribut | Nilai |
|---|---|
| Nama produk | MotoLog (nama sementara) |
| Versi dokumen | 1.0 |
| Status | Draft untuk validasi |
| Platform | Android, iOS, Web |
| Pasar utama | Indonesia |
| Arsitektur | Offline-first |

## 1. Product Overview

MotoLog adalah garasi digital lintas merek untuk mencatat riwayat servis, memantau jadwal perawatan komponen, memahami kebutuhan perawatan, dan menghitung total biaya kepemilikan sepeda motor (Total Cost of Ownership/TCO).

### 1.1 Latar belakang
- Pemilik motor sering lupa kapan komponen terakhir dirawat.
- Nota servis tersebar dan sulit direkap.
- Pengguna awam sulit memahami istilah teknis dan jadwal perawatan.
- Biaya pembelian, cicilan, servis, dan perbaikan jarang dicatat secara terintegrasi.
- Aplikasi tidak boleh bergantung pada satu merek atau bengkel resmi.

### 1.2 Tujuan
- Mempermudah pencatatan perawatan dengan friksi rendah.
- Menampilkan prioritas perawatan berdasarkan kilometer dan waktu.
- Menyediakan panduan komponen berbahasa Indonesia yang mudah dipahami.
- Memberikan transparansi biaya operasional dan kepemilikan.
- Memungkinkan penggunaan fitur inti tanpa internet setelah data lokal tersedia.

### 1.3 Target pengguna
- Pemilik motor harian.
- Pemilik beberapa motor dalam satu garasi.
- Pengguna awam yang membutuhkan panduan perawatan.
- Pengguna yang ingin mengontrol pengeluaran kendaraan.

### 1.4 Batasan produk
Aplikasi bukan marketplace bengkel, sistem diagnosis mekanis, sistem pembayaran kredit, atau pengganti pemeriksaan mekanik. Status kesehatan merupakan indikator jadwal, bukan jaminan kondisi fisik. Panduan harus merujuk pada manual kendaraan atau sumber yang dapat diverifikasi.

## 2. User Roles

| Role | Hak akses |
|---|---|
| Pengguna | Mengelola garasi, komponen, preset, odometer, servis, biaya, dan cicilan sendiri |
| Admin katalog | Mengelola merek, model, varian, bank komponen, panduan dan publikasi versi katalog |

Admin katalog tidak otomatis memiliki akses ke catatan pribadi pengguna.

## 3. Functional Requirements

### FR-01 — Garasi digital (MVP)
- Tambah, edit, arsipkan dan hapus kendaraan dengan konfirmasi.
- Pilih merek, model, tahun dan varian dari katalog; sediakan input manual jika belum tersedia.
- Simpan nama panggilan, tanggal perolehan, odometer awal pencatatan, odometer terkini, dan informasi pembelian opsional.
- Dukung banyak kendaraan dan pemilihan kendaraan aktif.
- Salin preset katalog ke instance kendaraan; kendaraan manual dapat dimulai dari bank komponen atau daftar kosong.

### FR-02 — Katalog dinamis dan panduan komponen (MVP)
Admin mengelola hierarki merek → model → varian/tahun serta bank komponen. Setiap preset memuat:
- Nama, kategori, identitas komponen stabil dan tindakan (`replace`, `inspect`, `clean`, atau tindakan lain yang didukung).
- Interval kilometer dan/atau bulan, mode pemicu, serta sumber referensi dan tanggal pembaruan.
- Fungsi, ciri aus, risiko keterlambatan, tips bengkel dalam bahasa awam.
- Relevansi terhadap tipe kendaraan, misalnya oli gardan, v-belt, roller, rantai/gir, radiator, pajak tahunan dan lima tahunan.

Satu komponen dapat memiliki beberapa tugas perawatan dengan interval independen, misalnya cek dan ganti. Pajak diperlakukan sebagai tugas administratif, bukan kondisi mekanis.

### FR-03 — Kustomisasi komponen dan preset pribadi (MVP)
- Ubah interval, mode pemicu, nama dan konfigurasi tugas yang diizinkan.
- Aktifkan/nonaktifkan komponen tanpa menghapus riwayat.
- Tambah komponen dari bank atau buat komponen bebas.
- Reset konfigurasi ke default katalog terbaru dengan konfirmasi, tanpa mereset riwayat servis.
- Simpan konfigurasi sebagai preset pribadi dan terapkan ke kendaraan lain setelah melihat pratinjau; jangan menyalin odometer, biaya atau riwayat servis.
- Perubahan preset pribadi tidak otomatis mengubah kendaraan yang pernah menggunakannya.

### FR-04 — Odometer (MVP)
- Input cepat odometer aktual dengan tanggal pencatatan.
- Simpan histori aktual; validasi nilai nonnegatif dan urutan pembacaan yang wajar.
- Koreksi pembacaan atau penggantian meter harus eksplisit dan dapat ditelusuri; jangan diam-diam mengurangi jarak kumulatif.
- Estimasi harian opsional berdasarkan rata-rata penggunaan yang diatur pengguna atau dihitung dari histori aktual yang cukup.
- Estimasi diberi label dan tidak menggantikan pembacaan aktual. Jangan gunakan estimasi sebagai odometer servis aktual tanpa konfirmasi pengguna.

### FR-05 — Jadwal dan status perawatan (MVP)
- Mode `both`: kilometer ATAU tanggal, mana yang lebih dulu tercapai.
- Mode `km_only`: hanya kilometer.
- Mode `time_only`: hanya tanggal.
- Tampilkan status Aman, Segera, Jatuh Tempo; tampilkan Belum Ada Data bila baseline tidak cukup untuk menentukan status secara andal.
- Tampilkan sisa kilometer, sisa waktu, servis terakhir, target berikutnya, serta penanda estimasi.
- Izinkan pengguna mengisi baseline terakhir yang diketahui atau menetapkan tanggal jatuh tempo langsung (misalnya STNK).
- Tugas nonaktif tidak masuk daftar prioritas.

### FR-06 — Catatan servis dan perbaikan (MVP)
Satu kunjungan dapat memiliki banyak item (header-detail).
- Header: kendaraan, tanggal, odometer aktual (jika diketahui), bengkel opsional, catatan.
- Detail: nama item, kategori, jenis suku cadang/jasa/perbaikan, jumlah, harga satuan, diskon opsional, tautan tugas perawatan opsional, tindakan yang dilakukan.
- Total dihitung dari detail; biaya tidak boleh negatif setelah diskon.
- Item rutin hanya mereset tugas yang relevan jika tindakan sesuai dan pekerjaan selesai. Jasa atau perbaikan insidental tidak otomatis mereset semua komponen.
- Penyimpanan header, detail, dan pembaruan jadwal berlangsung dalam satu transaksi lokal.
- Edit/hapus catatan memicu penghitungan ulang baseline dari histori valid terakhir, bukan sekadar mengurangi total.
- Catatan bertanggal lampau tidak boleh menimpa baseline yang lebih baru.
- Input cepat: tanggal, kendaraan aktif, odometer, item dan biaya; kolom lain opsional.

### FR-07 — Pembelian cash dan kredit (MVP)
- Cash: tanggal dan harga beli aktual.
- Kredit: DP, tenor, nominal cicilan rencana, tanggal mulai, biaya awal tambahan opsional.
- Catat pembayaran aktual per tanggal dan periode; dukung pembayaran sebagian, lebih awal atau terlambat.
- Tampilkan total pembayaran, sisa kewajiban berdasarkan kontrak yang dicatat, dan status lunas berdasarkan nominal yang benar-benar dibayar.
- Perubahan kontrak, denda atau pelunasan dipercepat harus dicatat eksplisit; aplikasi tidak menghitung bunga bank secara otomatis.
- Harga cash referensi pada kendaraan kredit tidak dihitung lagi sebagai pengeluaran aktual.

### FR-08 — Dashboard dan laporan biaya (MVP)
- Ringkasan garasi, kendaraan aktif, odometer dan daftar tugas prioritas.
- Total servis/perbaikan, rincian kategori, tren bulanan, biaya per kilometer.
- Pisahkan biaya operasional tercatat, pengeluaran pembelian, cicilan aktual, proyeksi kewajiban kredit, dan total pengeluaran kepemilikan aktual.
- Filter kendaraan dan periode; gunakan periode yang sama untuk pembilang dan penyebut cost/km.
- Pajak dapat dicatat sebagai kategori pengeluaran administratif tersendiri.
- Tampilkan keterbatasan data dan cakupan periode laporan.

### FR-09 — Pengingat (MVP in-app; notifikasi sistem tahap lanjutan)
- Daftar pengingat berdasarkan status tugas aktif.
- Urutkan jatuh tempo terlebih dahulu.
- Notifikasi lokal/push merupakan pengembangan lanjutan, bergantung pada izin dan kemampuan platform. Jangan menjanjikan pengingat latar belakang di semua browser.

### FR-10 — Administrasi dan publikasi katalog (MVP)
- CRUD merek, model, varian, bank komponen dan preset.
- Validasi interval, referensi, relevansi varian dan identitas stabil.
- Draft tidak terlihat oleh pengguna sampai dipublikasikan.
- Publikasi menghasilkan versi katalog monotonik dan change log atomik.
- Penghapusan katalog menggunakan tombstone/deprecation, bukan menghapus data historis kendaraan.

## 4. User Flow dan Information Architecture

### 4.1 Alur utama
1. Buka aplikasi → pilih/tambah kendaraan.
2. Pilih katalog atau input manual → isi odometer dan pembelian opsional.
3. Pratinjau preset → sesuaikan komponen → simpan garasi.
4. Dashboard menampilkan tugas prioritas.
5. Catat servis → tambah item → hubungkan tugas yang selesai → simpan.
6. Jadwal dan laporan biaya diperbarui otomatis.
7. Saat online, aplikasi memeriksa pembaruan katalog dan menjalankan merge.

### 4.2 Halaman pengguna
- Onboarding dan tambah kendaraan.
- Dashboard/garasi.
- Detail kendaraan dan histori odometer.
- Daftar komponen, detail panduan dan pengaturan tugas.
- Tambah/edit servis dan riwayat servis.
- Pembelian dan cicilan.
- Laporan biaya.
- Preset pribadi dan pembaruan katalog.
- Pengaturan aplikasi.

### 4.3 Halaman admin
Dashboard katalog, master kendaraan, bank komponen, editor preset, pratinjau perubahan, publikasi versi dan audit log.

## 5. Business Rules

### BR-01 — Perhitungan jadwal

```text
next_due_km = last_service_km + interval_km
next_due_date = add_calendar_months(last_service_date, interval_months)
remaining_km = next_due_km - effective_current_km
remaining_days = next_due_date - today_local
```

Gunakan kilometer kumulatif yang konsisten. Tanggal menggunakan hari kalender lokal; penambahan bulan pada akhir bulan dibatasi ke hari valid terakhir bulan tujuan. Tanggal jatuh tempo langsung dapat menggantikan perhitungan tanggal, misalnya pajak STNK.

### BR-02 — Status jadwal
- Jatuh Tempo: minimal satu pemicu aktif telah mencapai atau melewati batas.
- Segera: belum jatuh tempo, tetapi minimal satu pemicu aktif masuk ambang peringatan.
- Aman: seluruh pemicu aktif memiliki data cukup dan belum masuk ambang peringatan.
- Belum Ada Data: data pemicu tidak lengkap dan belum ada pemicu diketahui yang sudah jatuh tempo atau segera.
- Default usulan ambang: 10% interval kilometer (minimum 1 km) dan 14 hari kalender, dapat disesuaikan; bukan rekomendasi teknis pabrikan.
- `both` membutuhkan interval KM dan waktu yang valid; `km_only` hanya interval KM; `time_only` hanya interval waktu atau tanggal langsung.
- Interval harus positif. Tidak ada baseline berarti tidak boleh mengasumsikan komponen baru saja diganti.

Contoh: servis terakhir 10.000 km, interval 2.000 km atau 3 bulan. Jika odometer mencapai 12.000 km sebelum tiga bulan, tugas jatuh tempo. Angka ini hanya contoh logika, bukan interval untuk model tertentu.

### BR-03 — Perhitungan biaya

```text
item_total = quantity * unit_price - discount
service_total = sum(item_total)
maintenance_cost = sum(service_total)
operational_cost = maintenance_cost + recorded_administrative_cost
acquisition_cash = purchase_price + recorded_initial_fees
acquisition_credit_actual = DP + sum(actual_installment_payments) + recorded_initial_fees
TCO_actual = acquisition_actual + operational_cost
cost_per_km = operational_cost_in_period / actual_distance_in_period
```

- Simpan uang dalam integer rupiah; hindari floating-point untuk nilai uang.
- Jika jarak aktual periode tidak diketahui atau nol, cost/km = N/A.
- Gunakan pembacaan aktual yang membatasi periode pengukuran; tampilkan rentang aktual bila tidak sama dengan filter. Jangan membagi biaya satu bulan dengan jarak seumur kendaraan.
- TCO pada MVP adalah pengeluaran aktual yang tercatat, bukan TCO ekonomi lengkap. BBM, asuransi, depresiasi dan nilai jual kembali belum termasuk kecuali dikembangkan kemudian.
- Jangan menghitung item biaya dua kali antara servis, administrasi, pembelian dan cicilan.

## 6. Data Architecture

### 6.1 Tiga lapisan konfigurasi

```mermaid
flowchart TD
 A[Admin Master Catalog] -->|Salin preset / delta| C[Garage Instance]
 A -->|Referensi opsional| B[User Custom Template]
 B -->|Salin konfigurasi| C
 C --> D[Riwayat servis dan jadwal]
 C -->|Simpan konfigurasi| B
```

Admin preset adalah sumber default, user template adalah konfigurasi yang dapat digunakan ulang, garage instance adalah sumber konfigurasi aktif. Riwayat transaksi terpisah dari ketiganya.

### 6.2 Entitas utama (skema konseptual)

| Tabel | Field utama / fungsi |
|---|---|
| users | id, profile; identitas lokal atau akun bila sinkronisasi pribadi tersedia |
| brands | id, name, active |
| vehicle_models | id, brand_id, name |
| vehicle_variants | id, model_id, year_from, year_to, variant_name |
| component_bank | id, name, category, guide, source_ref |
| admin_presets | id, variant_id, version, status |
| admin_preset_items | id, preset_id, component_id, action, trigger_mode, interval_km, interval_months, guide, revision |
| user_templates | id, user_id, name, revision |
| user_template_items | id, template_id, source_item_id nullable, konfigurasi tugas |
| vehicles | id, user_id, variant_id nullable, nickname, manual_identity, acquired_at, archived_at |
| vehicle_components | id, vehicle_id, source_item_id nullable, origin, is_customized, enabled, action, trigger_mode, interval_km, interval_months, guide_snapshot, source_revision, pending_revision |
| maintenance_baselines | id, vehicle_component_id, baseline_km, baseline_date, explicit_due_date |
| odometer_logs | id, vehicle_id, recorded_at, actual_km, cumulative_km, correction_reason |
| service_logs | id, vehicle_id, service_date, odometer_km nullable, workshop, notes |
| service_items | id, service_log_id, vehicle_component_id nullable, action, category, quantity, unit_price, discount, completed |
| vehicle_purchases | id, vehicle_id unique, payment_type, cash_price, down_payment, tenor, planned_installment, contract_total, initial_fees, start_date |
| installment_payments | id, purchase_id, period, paid_at, amount, notes |
| administrative_expenses | id, vehicle_id, date, category, amount |
| catalog_versions | version, published_at |
| catalog_changes | version, entity_type, entity_id, operation, payload |
| local_sync_state | scope, last_catalog_version, last_sync_at |

`vehicle_components` merepresentasikan satu tugas perawatan per baris; beberapa tugas dapat merujuk pada komponen fisik yang sama. Tambahkan UUID, timestamps, foreign keys, indeks kendaraan/tanggal, dan unique constraints sesuai kebutuhan. Riwayat servis menggunakan snapshot nama/tindakan agar tetap terbaca setelah katalog berubah. Detail DDL dan tipe kolom final ditentukan saat technical design.

## 7. Offline-First dan Catalog Sync

### 7.1 Prinsip
- Drift lokal merupakan sumber data operasional aplikasi.
- PostgreSQL merupakan sumber katalog admin.
- Katalog awal dapat dibundel atau diunduh sekali; motor manual tetap dapat dibuat tanpa koneksi.
- Semua CRUD data pribadi MVP berjalan lokal tanpa internet.
- Sinkronisasi katalog tidak sama dengan backup atau sinkronisasi data pribadi lintas perangkat. Fitur terakhir belum ditetapkan untuk MVP.

### 7.2 Proses delta sync
1. Baca `last_catalog_version` lokal.
2. Ambil versi terbaru dan delta setelah versi lokal.
3. Validasi skema, urutan versi dan kelengkapan batch.
4. Terapkan perubahan katalog dan merge instance dalam transaksi lokal.
5. Simpan versi terakhir hanya setelah transaksi sukses.
6. Jika gagal, rollback dan retry dengan backoff. Jika delta sudah tidak tersedia, gunakan snapshot penuh tanpa menghapus data pribadi.

### 7.3 Merge rules

| Kondisi | Perilaku |
|---|---|
| Item katalog belum dikustomisasi | Update konfigurasi default dan panduan; pertahankan baseline dan histori |
| Item katalog sudah dikustomisasi | Pertahankan konfigurasi; simpan revisi baru sebagai pending dan tampilkan Ada update panduan |
| Item custom_user | Jangan diubah oleh admin |
| Item dinonaktifkan pengguna | Pertahankan status nonaktif saat merge |
| Item baru pada preset | Tawarkan penambahan melalui pratinjau; jangan membuat baseline fiktif |
| Item katalog deprecated | Tandai tidak lagi direkomendasikan; pertahankan instance dan histori |
| Reset ke default | Terapkan revisi terbaru setelah konfirmasi; hapus penanda custom yang relevan, pertahankan histori |

Perubahan pengguna terhadap konfigurasi menandai `is_customized=true`. `origin` membedakan `admin_preset`, `user_template`, dan `custom_user`; item bebas tetap terlindungi walaupun disalin melalui template. Gunakan ID sumber stabil, bukan nama, untuk pencocokan. Template pribadi tidak ditimpa otomatis. Pengguna dapat membandingkan revisi lama/baru, menerima update atau mempertahankan pengaturan sendiri. Merge harus idempotent dan tidak menduplikasi item.

## 8. Technical Architecture

| Layer | Teknologi |
|---|---|
| Client | Flutter Android/iOS/Web |
| State management | Riverpod |
| Local persistence | Drift + drift_flutter; SQLite native dan backend web berbasis WASM/storage browser yang kompatibel |
| Server database | PostgreSQL |
| Backend alternatif | Laravel REST API + PostgreSQL atau Supabase |
| Admin | Panel admin web dengan autentikasi dan RBAC |

Rekomendasi awal: Laravel + PostgreSQL jika prioritasnya kontrol publikasi, audit dan delta sync. Keputusan backend belum final; jangan mengimplementasikan dua backend sekaligus.

### 8.1 Struktur modul Flutter (usulan)

```text
lib/
  core/              # database, networking, sync, shared utilities
  features/
    garage/
    catalog/
    components/
    odometer/
    services/
    purchases/
    reports/
    reminders/
    settings/
```

Pisahkan UI, application/state, domain rules, repository dan data source. Business rules perawatan dan biaya harus dapat diuji tanpa UI.

### 8.2 Kontrak API katalog (usulan, jika REST)

| Method | Endpoint | Tujuan |
|---|---|---|
| GET | /api/v1/catalog/version | Versi publik terbaru |
| GET | /api/v1/catalog/snapshot | Snapshot katalog lengkap |
| GET | /api/v1/catalog/changes?since=VERSION | Delta terurut, paginasi jika perlu |
| POST | /api/v1/admin/catalog/publish | Publikasi draft atomik, admin only |

Delta memuat version, entity_type, entity_id, operation, payload dan penanda kelengkapan. Client tidak menaikkan versi sebelum seluruh batch yang relevan tersimpan. Jika memilih Supabase, kontrak yang setara dapat disediakan melalui RPC/Edge Functions dan kebijakan akses.

## 9. Non-Functional Requirements

- **Usability:** mobile-first, bahasa Indonesia sederhana, format rupiah dan kilometer, input cepat, aksesibilitas label dan kontras.
- **Reliability:** transaksi atomik, migration database teruji, retry sync, histori tidak hilang saat update katalog.
- **Security:** HTTPS, autentikasi admin, RBAC, validasi server, audit publikasi, tanpa secret server di client.
- **Privacy:** minimalkan data pribadi; jangan kirim catatan servis pribadi ke server katalog. Jelaskan lokasi penyimpanan dan risiko penghapusan data lokal.
- **Web compatibility:** uji dukungan WASM, penyimpanan persisten, mode privat, cache aplikasi dan pembatasan browser. Offline web berlaku setelah aplikasi/aset berhasil dimuat dan tersimpan; bukan jaminan untuk kunjungan pertama.
- **Maintainability:** unit test business rules, integration test Drift dan sync, widget test alur inti, migration test setiap perubahan skema.
- **Performance:** operasi lokal harus responsif; usulan target simpan servis <1 detik pada perangkat uji normal, perlu benchmark.
- **Data portability:** ekspor/backup dan pemulihan direncanakan sebelum penggunaan produksi luas; MVP lokal berisiko kehilangan data jika aplikasi/storage dihapus.

## 10. Acceptance Criteria

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| AC-01 | Tambah dua kendaraan | Konfigurasi, histori dan biaya masing-masing terisolasi |
| AC-02 | Motor tidak ada di katalog | Pengguna dapat membuat kendaraan manual |
| AC-03 | Mode both mencapai KM lebih dulu | Status Jatuh Tempo |
| AC-04 | Mode time_only melewati tanggal | Status Jatuh Tempo tanpa odometer |
| AC-05 | Baseline belum tersedia | Tidak mengklaim Aman tanpa data cukup |
| AC-06 | Simpan servis tiga item | Satu header, tiga detail, total benar |
| AC-07 | Catat cek tanpa penggantian | Jadwal ganti tidak direset |
| AC-08 | Hapus servis terbaru | Baseline dihitung ulang dari histori sebelumnya |
| AC-09 | Update item default | Konfigurasi berubah, histori tetap |
| AC-10 | Update item customized | Konfigurasi tetap, revisi pending terlihat |
| AC-11 | Update katalog saat ada item bebas | Item bebas tidak berubah |
| AC-12 | Delta yang sama diproses ulang | Tidak ada duplikasi |
| AC-13 | Delta gagal di tengah transaksi | Versi dan data sebelumnya tetap konsisten |
| AC-14 | DP Rp3 juta dan dua cicilan Rp1 juta | Pengeluaran akuisisi aktual Rp5 juta, tanpa biaya awal lain |
| AC-15 | Jarak periode nol/tidak diketahui | Cost/km N/A |
| AC-16 | Internet terputus setelah setup | CRUD garasi, servis dan laporan tetap berfungsi |
| AC-17 | Terapkan preset pribadi ke motor lain | Hanya konfigurasi disalin, bukan histori |
| AC-18 | Reset ke default | Jadwal dihitung dengan konfigurasi terbaru tanpa menghapus baseline |
| AC-19 | Pembacaan estimasi tersedia | Label estimasi terlihat dan histori aktual tidak berubah |
| AC-20 | Admin menyimpan draft | Client tidak menerima perubahan sebelum publikasi |

## 11. Roadmap

### Tahap 1 — Foundation
Flutter, Riverpod, Drift, migrasi, model domain, garasi, odometer, seed katalog.

### Tahap 2 — Maintenance MVP
Komponen, panduan, kustomisasi, preset pribadi, dual-trigger, input servis header-detail, penghitungan ulang baseline.

### Tahap 3 — Financial MVP
Cash/kredit, cicilan, biaya administratif, dashboard, filter, cost/km dan TCO aktual.

### Tahap 4 — Catalog Administration dan MVP Release
Panel admin, versioning, delta sync, merge, pengujian offline dan lintas platform, validasi panduan, UAT.

### Tahap 5 — Pengembangan lanjutan
Backup/restore, ekspor PDF/CSV, sinkronisasi akun lintas perangkat, notifikasi sistem, foto nota, pencatatan BBM/asuransi, depresiasi dan nilai jual kembali. Prioritas belum disepakati.

## 12. Success Metrics (usulan)
- Waktu median pencatatan servis sederhana.
- Persentase pengguna yang berhasil menambah kendaraan dan mencatat servis pertama.
- Persentase transaksi lokal yang berhasil saat offline.
- Tingkat keberhasilan delta sync dan jumlah konflik yang merusak data (target nol kehilangan histori).
- Retensi pengguna dan penggunaan laporan biaya.

Target numerik selain yang disebutkan perlu ditetapkan setelah uji pengguna; analitik tidak boleh mengirim data pribadi tanpa dasar dan persetujuan yang sesuai.

## 13. Keputusan Terbuka
- Nama dan identitas visual final.
- Pilihan Laravel atau Supabase.
- Model akun pengguna, backup dan sinkronisasi pribadi lintas perangkat.
- Ambang Segera dan metode estimasi odometer final.
- Cakupan merek/model awal serta sumber dan proses verifikasi panduan.
- Apakah biaya BBM, asuransi dan depresiasi masuk MVP atau fase berikutnya.
- Kebijakan ekspor, penghapusan data dan retensi.

## 14. Instruksi untuk AI Coding Agent
- Jadikan PRD ini sumber kebutuhan, bukan asumsi bahwa semua keputusan terbuka sudah disetujui.
- Mulai dari model domain, skema Drift, migrasi, repository dan unit test; lanjutkan UI per modul.
- Gunakan data dummy yang diberi label untuk pengujian; jangan mengarang interval servis pabrikan sebagai data resmi.
- Jangan hardcode daftar komponen berdasarkan merek di UI.
- Jangan menimpa kustomisasi atau menghapus histori ketika katalog berubah.
- Implementasikan transaksi dan penghitungan ulang sebelum fitur laporan.
- Jangan mengimplementasikan sinkronisasi pribadi, pembayaran nyata, atau fitur lanjutan tanpa persetujuan.
- Setiap tahap harus memenuhi acceptance criteria terkait dan menyertakan dokumentasi setup serta hasil pengujian.

## 15. Deskripsi Produk

MotoLog membantu pemilik sepeda motor mencatat, memantau, dan memahami perawatan serta biaya kepemilikan kendaraan dalam satu garasi digital. Pengguna dapat memilih motor dari katalog lintas merek, menyesuaikan panduan dan jadwal perawatan, mencatat servis, serta melacak pembelian cash maupun kredit. Dengan pendekatan offline-first, pencatatan tetap praktis tanpa harus selalu terhubung ke internet.
