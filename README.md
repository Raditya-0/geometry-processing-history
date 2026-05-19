# Sejarah Geometry Processing

Repository ini berisi kumpulan halaman web yang merangkum sejarah dan algoritma-algoritma fundamental dalam bidang **Geometry Processing** (Pemrosesan Geometri). 

## Timeline Algoritma

Proyek ini mencakup eksplorasi dari paper / algoritma klasik berikut:

- **[1987] Marching Cubes** (`1987_marching_cubes.html`)
  Algoritma klasik untuk mengekstraksi *polygonal mesh* dari *scalar field* (seperti data medis MRI/CT scan).
- **[1997] Quadric Error Metrics / QEM** (`1997_qem.html`)
  Metode populer untuk *mesh simplification* (penyederhanaan mesh) yang efisien dengan mempertahankan fitur bentuk asli.
- **[2001] Laplacian Surface Editing** (`2001_laplacian.html`)
  Teknik *mesh editing* yang mempertahankan detail geometris lokal saat model mengalami deformasi.
- **[2006] Poisson Surface Reconstruction** (`2006_poisson.html`)
  Algoritma rekonstruksi permukaan 3D dari himpunan titik (*point cloud*) yang tangguh terhadap *noise*.
- **[2011] KinectFusion** (`2011_kinectfusion.html`)
  Sistem rekonstruksi 3D secara *real-time* menggunakan sensor kedalaman gerak (seperti Microsoft Kinect).

## Struktur Proyek

- `index.html` : Halaman utama (beranda) yang menghubungkan semua halaman linimasa algoritma.
- `*.html` : Halaman detail untuk masing-masing algoritma di tahun yang bersangkutan.

## Cara Menjalankan

Tidak diperlukan proses instalasi khusus. Anda dapat melihat proyek ini dengan:

1. Clone / Download repository ini.
2. Buka file `index.html` menggunakan web browser modern (Google Chrome, Firefox, Edge, Safari, dll).
3. Navigasikan ke masing-masing tahun untuk melihat penjelasan mendetail tentang algoritmanya.
