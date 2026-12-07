Eksperimen Prioritas Penanganan Kemiskinan (RF + Entropy + TOPSIS)

Deskripsi
Repositori ini berisi kode dan data untuk project akhir mata kuliah Sistem Pengambilan Keputusan, Teknik Komputer, Universitas Negeri Makassar. Penelitiannya menentukan daerah prioritas penanganan kemiskinan pada 514 kabupaten/kota di 34 provinsi Indonesia.

Alurnya ada tiga tahap:
1. Random Forest menyaring daerah yang diklasifikasikan miskin (P0 > 20%).
2. Entropy menghitung bobot enam kriteria dari daerah yang lolos.
3. TOPSIS mengurutkan daerah tersebut.
Ada tiga skenario: A (Random Forest dilatih dan diuji pada data yang sama), C (Random Forest dengan prediksi out-of-fold, 5-fold CV), dan D (tanpa Random Forest, sebagai pembanding). Hasil peringkat dibandingkan dengan P0 aktual memakai korelasi Spearman, lalu diuji sensitivitasnya terhadap bobot dan perlakuan PDRB.

Naskah jurnal lengkapnya ada di file terpisah dan tidak disertakan di repositori ini.
Isi Repositori
- Eksperimen_514_RF_Entropy_TOPSIS.ipynb : notebook eksperimen
- Klasifikasi Tingkat Kemiskinan di Indonesia.csv : dataset
- Prioritas_Kemiskinan_RF_Entropy_TOPSIS.xlsx : tabel hasil peringkat
- README.md : file ini

Sumber Dataset
Dataset "Klasifikasi Tingkat Kemiskinan di Indonesia" diambil dari Kaggle dan berasal dari Badan Pusat Statistik (BPS). Isinya 514 kabupaten/kota dengan 13 atribut. Enam atribut dipakai sebagai kriteria: rata-rata lama sekolah, pengeluaran per kapita disesuaikan, umur harapan hidup, akses sanitasi layak, akses air minum layak, dan PDRB (ln). Kolom P0 dipakai untuk membentuk label miskin dan sebagai acuan evaluasi saja, bukan sebagai fitur.

Link Kaggle: https://www.kaggle.com/datasets/ldausl/klasifikasi-tingkat-kemiskinan-di-indonesia

Cara Menjalankan
1. Clone repositori ini atau download sebagai ZIP.
2. Install dependensi.
3. Pastikan file CSV berada di folder yang sama dengan notebook.
4. Buka notebook dengan Jupyter Notebook, JupyterLab, atau VS Code, lalu jalankan semua sel dari atas ke bawah (Run All).

Jika memakai Google Colab, upload file CSV ke sesi Colab terlebih dahulu, lalu jalankan semua sel. File Excel hasil bersifat opsional dan tidak diperlukan untuk menjalankan notebook.

Dependensi
Library yang dipakai:
- pandas
- numpy
- scikit-learn
- scipy
- matplotlib
- notebook (Jupyter)

Cara install:
pip install pandas numpy scikit-learn scipy matplotlib notebook

Anggota Kelompok
Fitri Afrianti, Abdul Rahman, Fionagita Sabir

Dosen pengampu: 

Dewi Fatmarani Surianto, S.Kom., M.Kom.

Nur Azizah Eka Budiarti, S.Kom., M.Kom. 
