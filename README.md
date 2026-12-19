# Latihan CI/CD — Pipeline Kualitas Kode

Proyek latihan Pertemuan 12 (Automasi CI/CD) mata kuliah Standarisasi Coding.

- **Nama:** Permana Aji Bayu Laksono
- **NIM:** E41251170
- **Kelas:** D

## Menjalankan Lint dan Test Secara Lokal

```bash
python -m venv venv
source venv/bin/activate          # Windows PowerShell: venv\Scripts\Activate.ps1
pip install -r requirements.txt
pre-commit install                # aktifkan hook sebelum commit

ruff check .                      # lint
black --check .                   # cek format
pytest --cov=main --cov-report=term-missing --cov-fail-under=80
```

## Ringkasan Pipeline CI

File: `.github/workflows/ci.yml`. Berjalan pada setiap push ke `main` dan setiap
pull request ke `main`. Satu job bernama `quality` dengan urutan langkah:

1. Checkout kode
2. Setup Python 3.11 (dengan cache pip)
3. Install dependencies
4. Lint dengan **Ruff**
5. Cek format dengan **Black**
6. Jalankan test dengan **pytest** dan ukur coverage
7. (Opsional) Unggah laporan coverage ke **Codecov**

Branch protection pada `main` mewajibkan pull request dan status check `quality`
yang hijau sebelum merge, sehingga kode yang gagal lint, format, atau coverage
tidak bisa masuk.

## Threshold Coverage

Minimal **80%** (`--cov-fail-under=80`). Pipeline otomatis gagal jika coverage
di bawah angka itu.

## Pre-commit Hook

`.pre-commit-config.yaml` menjalankan Ruff (dengan `--fix`) dan Black sebelum
setiap commit. Kode yang tidak standar tidak dapat di-commit.
