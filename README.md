# UAS Machine Learning: K-Means, PCA, dan Q-Learning

| | |
|---|---|
| **Nama** | Annisa Ananda Putri |
| **NIM** | 221011400293 |
| **Kelas** | Reg B |
| **random_state** | 93 (dua digit terakhir NIM) |

Seluruh model dan metrik (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`, `draw_grid`) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai pada soal bonus untuk perbandingan.

## Isi repositori
- `tugas_UAS.ipynb`: notebook lengkap, sudah dijalankan beserta output dan grafik
- `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv`: dataset

## Ringkasan hasil

### Bagian A: K-Means (Kopi_Data.csv, 120 pelanggan)
- Inisialisasi acak memengaruhi hasil: dari 10 `random_state`, inertia berkisar 23,69 sampai 105,25. `kmeans_best` (n_init=10) mengambil inertia terkecil.
- **K terpilih = 4**: elbow (inertia 50,16 menjadi 23,69 lalu melandai) dan silhouette tertinggi (**0,6325**) sepakat.
- Segmen pelanggan: sering datang tapi hemat (35), reguler menengah (31), belanja besar/premium (24), jarang datang dan belanja kecil (30).
- Pelanggan baru P1 sampai P5 masuk cluster 0, 3, 2, 1, 2. P5 paling meragukan (d1/d2 = 0,83).

### Bagian B: PCA + K-Means (Smartphone_Data.csv, 120 HP, 7 fitur)
- Explained variance: PC1 44,52%, PC2 34,43% (kumulatif 2 komponen = **78,95%**). Untuk minimal 80% dibutuhkan **3 komponen** (85,81%).
- PC1 = tingkat spesifikasi/harga. PC2 = ukuran fisik dan baterai.
- **K terpilih = 4** (silhouette pada ruang PCA = **0,709**). K-Means pada PCA vs 7 fitur hanya berbeda untuk **3 dari 120 HP**.
- Segmen: Flagship (27), Mid-range (33), Baterai jumbo/performa (30), Entry-level (30).
- HP baru: H1 Entry-level, H2 Flagship, H3 Baterai jumbo/performa, H4 Mid-range. Tanpa scaling, keempatnya masuk satu cluster yang sama (3 dari 4 salah).

### Bagian C: Q-Learning (Maze_Map.csv, labirin 7 x 9 dengan lumpur)
- Jalur manual (terverifikasi BFS): lewat lumpur = 8 langkah, total +4. Tanpa lumpur = 10 langkah, total **+11** (lebih baik).
- Random agent (1000 episode): 93,3% jatuh ke lubang, hanya 3,9% sampai goal.
- Q-Learning (alpha 0,1; gamma 0,9; 500 episode): reward rata-rata 50 episode pertama **-42,32**, 50 episode terakhir **+8,60**. Hampir selalu sampai goal mulai sekitar episode ke-200.
- **Jalur yang dipelajari**: (0,0), (1,0), (2,0), (2,1), (2,2), (3,2), (4,2), (4,1), (4,0), (5,0), (6,0) = 10 langkah, total reward **+11**, tidak melewati lumpur.
- Eksperimen reward lumpur: -1 dan -2 lewat lumpur, -5 dan -10 menghindari lumpur. Titik seimbang pada **-3** (hasil bervariasi antar seed pada 500 episode).
- Hyperparameter: alpha = 0,01 gagal mencapai goal dalam 500 episode. epsilon_decay = 0,999 membuat reward training rendah (-25,16) walaupun policy akhirnya benar.

### Bagian D dan Bonus
- Jawaban konsep di notebook, termasuk verifikasi percobaan reward langkah +1 (agent berputar dan tidak mencapai goal).
- Bonus scikit-learn: scaling, explained variance, dan loading identik. K-Means identik pada sebagian besar kasus. Selisih kecil pada inertia disebabkan inisialisasi k-means++ vs acak.

## Catatan menjalankan
Letakkan notebook dan ketiga file CSV di folder yang sama, lalu *Run All*. Library: `numpy`, `pandas`, `matplotlib` (dan `scikit-learn` hanya untuk sel bonus).
