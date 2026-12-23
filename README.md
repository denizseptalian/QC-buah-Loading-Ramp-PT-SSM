# QC Buah Sawit Loading Ramp PT SSM

Aplikasi Streamlit untuk quality control buah kelapa sawit (TBS) di loading ramp. Model YOLOv8 mendeteksi dan menghitung buah per kelas kematangan dari foto atau kamera, lalu menampilkan rekap jumlahnya.

## Isi repositori

- `oilpalm.py`: aplikasi Streamlit
- `best.pt`: bobot model YOLOv8 (sekitar 50 MB)
- `logo.png, Foto.png, foto.jpg`: gambar tampilan dan contoh
- `requirements.txt, packages.txt`: daftar paket

## Menjalankan secara lokal

```bash
pip install -r requirements.txt
streamlit run oilpalm.py
```

Untuk Streamlit Community Cloud, `requirements.txt` berisi paket Python dan `packages.txt` berisi paket sistem (apt) yang dibutuhkan.
