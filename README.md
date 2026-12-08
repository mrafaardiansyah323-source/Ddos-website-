
# Ddos-website-

HTTP load tester dalam Python. Interactive: pilih mode, masukin port, masukin URL, jalan. Termux-compatible, standard library only.

## Requirements

- Python 3.9+
- Terminal (Termux, Linux, macOS, WSL)
- Tidak butuh `pip install` — semua stdlib
- Optional: `pysocks` (hanya kalau pakai proxy `socks5://`)

## Install

```bash
git clone https://github.com/mrafaardiansyah323-source/Ddos-website-.git
cd Ddos-website-
```

Di Termux, tambahan:

```bash
pkg update && pkg upgrade -y
pkg install -y python
termux-wake-lock
```

## Usage

```bash
python flood.py
```

Prompt berurutan:

```
Pilih mode [1/2/3/0]:       1 = DoS, 2 = DDoS, 3 = dry-run, 0 = keluar
Port target:                port yang listen di target (80/443/8080/custom)
URL target:                 full URL, termasuk path
Vektor [1-4]:               1 = HTTP, 2 = TCP, 3 = UDP, 4 = MIX
Path file proxy:            (muncul di mode 2)
Jumlah thread [300]:        worker paralel
Mulai? [y/N]:               konfirmasi
```

Setelah `y`, jalan sampai `Ctrl-C`. Stats tiap 2 detik:

```
total=  182344 ok=  180001 err=  2343 r/s= 1520.3 e/s=   12.1 bw=  8402.3KB/s
```

## Mode

| Mode | Nama | IP asal | Kapan dipakai |
|------|------|---------|---------------|
| 1 | DoS | satu (IP kamu) | target tanpa WAF per-IP, uji server sendiri |
| 2 | DDoS | banyak (rotasi proxy) | target dengan per-IP rate limit, butuh proxy list |
| 3 | Dry-run | satu, 1 request | cek reachability sebelum flood |

Mode 2 tanpa file proxy otomatis fallback ke mode 1.

## Vektor

| Vektor | Protokol | Efektif untuk |
|--------|----------|---------------|
| HTTP | GET/POST/HEAD mix, TLS wrap | aplikasi web, API server |
| TCP | raw socket, 8 KB garbage | accept-queue exhaustion, port non-HTTP |
| UDP | datagram random | target dengan layanan UDP (DNS, game, VoIP) |
| MIX | HTTP 70% + TCP 30% | variasi umum |

Catatan: UDP flood ke port TCP (misal 443 yang cuma listen TCP) tidak berdampak.

## Proxy

Format file proxy, satu per baris:

```
http://1.2.3.4:8080
http://user:pass@5.6.7.8:3128
socks5://9.10.11.12:1080
```

- Baris diawali `#` diabaikan
- Tanpa skema → default `http://`
- `socks5://` butuh `pysocks`; tanpa itu fallback ke direct
- Proxy dipilih random per request

## Tuning

Termux membatasi file descriptor per proses (~1024–2048). 300 thread aman; 500+ bisa nyentuh limit. Kalau error `Too many open files` muncul, turunkan thread ke 250 atau jalankan `ulimit -n 4096` (butuh root di sebagian build).

## Legal

Script ini untuk pengujian beban terhadap sistem yang kamu miliki atau punya izin tertulis untuk diuji. Menjalankan terhadap sistem tanpa izin melanggar hukum di hampir semua yurisdiksi — UU ITE (Indonesia), CFAA (AS), Computer Misuse Act (UK), dan setara di negara lain.

Penulis tidak bertanggung jawab atas penyalahgunaan.

## Lisensi

MIT — lihat `LICENSE`.
