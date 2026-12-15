# HR Analytics dengan SQL (MySQL)

Analisis data HR sebuah perusahaan fiktif (311 karyawan) menggunakan **MySQL**, untuk menjawab pertanyaan bisnis seputar **performa, diversity, rekrutmen, turnover, dan keadilan gaji**.

## 📂 Isi Repository

| File | Isi |
|---|---|
| `hr_dataset_mysql.sql` | `CREATE TABLE` + `INSERT` 311 baris data yang sudah dibersihkan |
| `hr_analisis_queries.sql` | Query analisis untuk 5 pertanyaan bisnis utama |
| `latihan_sql_hr_kunci_jawaban.sql` | 28 soal latihan SQL (easy → hard) beserta jawabannya |

## 🗂️ Dataset

**Human Resources Data Set (v14)** oleh Dr. Rich Huebner & Dr. Carla Patalano (New England College of Business), tersedia di Kaggle. Dataset ini **sintetis** (bukan data karyawan asli) dan dibuat untuk pembelajaran HR analytics. Kondisinya merupakan potret awal 2019.

Kolom utama: nama, posisi, department, manager, gaji, tanggal lahir, tanggal masuk/keluar, alasan keluar, sumber rekrutmen, performance score, engagement survey, kepuasan kerja, absensi, dan keterlambatan.

## 🧹 Data Cleaning

Dataset ini sengaja dibuat tidak sempurna. Yang dibersihkan:

- Nama karyawan (format "Last, First") yang terpotong menjadi dua kolom karena koma
- Spasi berlebih di teks (mis. `"Production       "`, `"M "`)
- Tanggal diubah ke tipe `DATE`; DOB 2 digit (`07/10/83`) dikonversi ke `1983-07-10`
- Kode pos disimpan sebagai teks supaya angka 0 di depan tidak hilang
- Nilai kosong (`date_of_termination`, `manager_id`) diubah menjadi `NULL`
- Penulisan `yes/no` diseragamkan menjadi `Yes/No`

Ada juga beberapa kolom ID yang tidak konsisten dengan kolom teksnya (mis. `dept_id`, `manager_id`). Karena itu analisis memakai **kolom teks** (`department`, `manager_name`, `performance_score`).

## ❓ Pertanyaan Bisnis & Temuan

**1. Apakah atasan berpengaruh pada performance score?**
Selisih rata-rata skor antar manager kecil (±0,2 dari rata-rata department). Performa rendah lebih terkait dengan **engagement rendah** dan **keterlambatan**: rata-rata engagement karyawan PIP 2,2, sedangkan Exceeds 4,5.

**2. Bagaimana profil diversity organisasi?**
Dari karyawan aktif, 56% wanita dan 40% non-White. Di level manajerial porsinya turun menjadi 36% wanita dan 32% non-White.

**3. Sumber rekrutmen mana yang terbaik untuk diversity?**
*Diversity Job Fair* menghasilkan 100% kandidat non-White, tetapi turnover-nya tinggi (55%). *Indeed* dan *LinkedIn* menyumbang karyawan non-White terbanyak dengan turnover ~24%.

**4. Siapa yang cenderung keluar?**
Turnover keseluruhan 33%, tertinggi di Production (40%). Karyawan dengan skor *Needs Improvement* turnover-nya 56%. Query yang disediakan juga menyiapkan dataset tanpa *data leakage* untuk model prediksi.

**5. Apakah gaji sudah adil?**
Setelah dibandingkan **di posisi yang sama**, tidak ditemukan gap gaji gender maupun ras yang sistematis (rata-rata selisih < ±1%).

## 🛠️ Cara Menjalankan

1. Buka `hr_dataset_mysql.sql` di MySQL Workbench, jalankan semua (⚡) → database `hr_analytics` terbentuk.
2. Buka `hr_analisis_queries.sql`, jalankan Bagian 0 (membuat view `v_hr`) sekali.
3. Jalankan query lain satu per satu dengan **Ctrl+Enter**.

## 🧠 Skill SQL yang Digunakan

`SELECT` · `WHERE` · `GROUP BY` · `HAVING` · `CASE WHEN` · agregasi bersyarat · fungsi tanggal · `VIEW` · subquery · CTE (`WITH`) · window function (`ROW_NUMBER`, `RANK`, `NTILE`, `SUM OVER`, `AVG OVER`)

---
**Nabila** · Intern HR Data Analyst

