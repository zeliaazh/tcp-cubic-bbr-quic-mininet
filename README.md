# Evaluasi Kinerja TCP CUBIC, TCP BBRv1, dan QUIC Reno pada Mininet

Repositori ini berisi kode eksperimen, dataset, dan berkas analisis untuk penelitian evaluasi kinerja TCP CUBIC, TCP BBRv1, dan QUIC Reno pada jaringan teremulasi Mininet dengan variasi packet loss.

## Research Overview

Penelitian ini mengevaluasi kinerja tiga protokol transport, yaitu TCP CUBIC, TCP BBRv1, dan QUIC Reno, pada lima tingkat packet loss: 0%, 2%, 5%, 10%, dan 15%.

Eksperimen dirancang dengan 10 pengulangan untuk setiap kombinasi protokol dan tingkat packet loss, sehingga terdapat 150 percobaan terencana.

## Experimental Environment

| Komponen | Versi |
|---|---|
| Operating System | Ubuntu 20.04.6 LTS |
| Linux Kernel | 5.15.0-139-generic |
| Mininet | 2.3.0.dev6 |
| Open vSwitch | 2.13.8 |
| Python | 3.8.10 |
| aioquic | 1.2.0 |
| iperf3 | 3.7 |

## Network Configuration

- Topologi: H1–S1–H2
- Switch: Open vSwitch (OVSBridge)
- Kapasitas link: 10 Mbps
- Delay: 10 ms per link
- Queue: 20 paket
- Packet loss: 0%, 2%, 5%, 10%, dan 15%
- Ukuran data transfer: 10.000.000 byte
- Jumlah pengulangan: 10 kali per kombinasi

Packet loss diterapkan pada link H1–S1, sedangkan link H2–S1 menggunakan packet loss 0%.

## Repository Contents

- `experiment/`: skrip eksperimen TCP, QUIC, dan pelaksanaan pengujian.
- `data/`: dataset hasil eksperimen dalam format CSV.
- `analysis/`: skrip analisis dan hasil perhitungan dalam format Excel.
- `docs/`: dokumentasi tambahan penelitian.

## Dataset

Dataset utama tersedia pada:

`data/hasil_eksperimen_revisi.csv`

Dataset ini memuat 150 percobaan terencana. Analisis menggunakan data yang berstatus berhasil, selesai, dan menerima jumlah byte sesuai target. Percobaan yang gagal tidak diperlakukan sebagai nilai goodput nol.

Dataset asli disertakan tanpa perubahan.

## Requirements

Perangkat lunak yang dibutuhkan meliputi:

- Ubuntu Linux
- Mininet
- Open vSwitch
- Python 3
- aioquic
- pandas
- NumPy
- SciPy
- Matplotlib

Pastikan modul kernel untuk TCP CUBIC dan BBR tersedia pada sistem.

## Running the Experiment

Jalankan eksperimen menggunakan skrip utama yang tersedia pada folder `experiment`.

**Perintah eksekusi final akan dicantumkan setelah nama file dan argumen skrip diverifikasi.**

## Running the Analysis

Skrip analisis digunakan untuk mengolah dataset CSV dan menghasilkan ringkasan statistik serta visualisasi hasil eksperimen.

**Perintah analisis final akan dicantumkan setelah nama skrip dan dependensinya diverifikasi.**

## Notes and Limitations

- Eksperimen dilakukan pada lingkungan virtualisasi.
- Urutan pengujian dilakukan secara berurutan, bukan diacak.
- Terdapat percobaan berstatus error pada dataset; percobaan tersebut tidak dimasukkan ke perhitungan goodput.
- Hasil penelitian merepresentasikan pengujian pada konfigurasi eksperimen yang dijelaskan dalam repositori ini.

## Citation

Jika menggunakan kode atau dataset ini, silakan merujuk pada publikasi penelitian terkait.

DOI: To be assigned after Zenodo publication.

## Author

Azelia Syamsa Azizah  
Program Studi Sistem Telekomunikasi  
Universitas Pendidikan Indonesia (UPI) Purwakarta

Source code, experimental dataset, and analysis files for evaluating TCP CUBIC, TCP BBRv1, and QUIC Reno performance under varying packet loss conditions using Mininet.
