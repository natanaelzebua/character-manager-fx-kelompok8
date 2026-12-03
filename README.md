# Character Manager FX v0.7 — Kelompok [Kode Kelompok]

Migrasi Character Manager dari Swing (v0.6) ke JavaFX + FXML (v0.7).
Mata Kuliah Java Visual (SIH-6406) · UNPRI Prodi Sistem Informasi.

## Anggota dan Peran
| Nama | NIM | Peran | Username GitHub | Branch |
|------|-----|-------|-----------------|--------|
| Veva Tarigan | 253303621280 | Model Manager      | vevatarigan-source | feature/model |
| Abil Febrian Panggabean | 253303621266 | View Manager       | abilgaming01811-oss | feature/view |
| Natanael Lata Saro Agassi Zebua | 253303621260 | Controller Manager | natanaelzebua | feature/controller |

## Teknologi
Java 17 · JavaFX 21 · Maven · Scene Builder · VS Code

## Cara Menjalankan
    git clone https://github.com/natanaelzebua/character-manager-fx-kelompok8
    cd character-manager-fx-kelompok8
    mvn javafx:run

## Struktur Project
```text
    src/main/java/com/unpri/charactermanager/
      CharacterManagerApp.java
      model/       (Model Manager)
      view/        (CharacterController — Controller Manager)
    src/main/resources/com/unpri/charactermanager/view/
      CharacterView.fxml   (View Manager)
    src/test/java/com/unpri/charactermanager/
      ModelCheck.java      (Model Manager)
```

## Alur MVC (tombol Simpan)
View (klik Simpan) -> Controller.handleSave() -> Model.addCharacter()
-> Controller.refreshList() -> View (kartu dan bar status diperbarui)

## Screenshot
![Aplikasi kosong](docs/01-kosong.png)
![Aplikasi berisi data](docs/02-data.png)
![Pesan error validasi](docs/03-error.png)
![Scene Builder](docs/04-scene-builder.png)

## Bukti Model Bersih
Perintah: grep -rn "javafx\|javax.swing" src/main/java/com/unpri/charactermanager/model
Hasil: (kosong)

## Tabel Uji
| No | Input | Hasil diharapkan | Hasil nyata | Lapisan yang menangkap |
|----|-------|------------------|-------------|------------------------|
| 1  | Nama kosong (`"   "`) | Pesan `"Nama wajib diisi"` dan border `nameField` merah | Sesuai harapan | Controller |
| 2  | Nama < 3 karakter (`"Al"`) | Pesan `"Nama harus 3-20 karakter"` | Sesuai harapan | Controller |
| 3  | Nama mengandung angka/simbol (`"Arjuna123"`) | Pesan `"Nama hanya huruf dan spasi"` | Sesuai harapan | Controller |
| 4  | Nama duplikat beda kapital (`"arjuna"`) | Pesan `"Nama sudah dipakai"` | Sesuai harapan | Controller & Model |
| 5  | Level bukan angka (`"abc"`) | Pesan `"Level harus berupa angka"` dan border `levelSpinner` merah | Sesuai harapan | Controller |
| 6  | Level 0 (di luar rentang 1–99) | Pesan `"Level harus 1-99"` | Sesuai harapan | Model |
| 7  | Role `MAGE` dengan Level 65 (> 60) | Pesan `"Level MAGE maksimal 60"` | Sesuai harapan | Model |
| 8  | Input valid (`"Gatotkaca"`, `WARRIOR`, Level `10`) | Tersimpan, kartu muncul (`HP:200 \| ATK:60`), pesan hijau `"Tersimpan: Gatotkaca"` | Sesuai harapan | Controller & Model |
| 9  | Klik tombol **Reset** setelah mengisi form / muncul error | Form kembali kosong (`WARRIOR`, Lv.1) dan pesan error hilang tanpa menambah data | Sesuai harapan | Controller |
| 10 | Centang checkbox **Tampilkan hanya MAGE** | Daftar kartu hanya menampilkan role `MAGE`, total & rata-rata level tetap menghitung semua karakter | Sesuai harapan | Controller |

## Kolaborasi Git
- Merge strategy: [Squash and merge / Merge commit]
- Pull Request yang sudah merged:
  - [PR #1 judul](url)
  - [PR #2 judul](url)
  - [PR #3 judul](url)

## Pembagian Kerja (jika kelompok 2 orang, tulis perangkapan peran)
[uraian singkat]

## Analisis Individu (Google Docs, Bagian E di AP22)
- [Nama 1]: [link]
- [Nama 2]: [link]
- [Nama 3]: [link]