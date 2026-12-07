# CONTRACT — Character Manager v0.7

## 1. Model (milik: Juni Swanto Halawa)
Package: com.unpri.charactermanager.model

| Class            | Anggota yang dipakai Controller                          |
|------------------|----------------------------------------------------------|
| Character        | new Character(name, type, level) -> IllegalArgumentException |
|                  | jika nama kosong / type null / level di luar 1-99        |
|                  | getName(), getType(), getLevel(), getHitPoints(),        |
|                  | getAttackPower()                                         |
| CharacterType    | enum (sama persis dengan v0.6)                           |
| CharacterManager | boolean addCharacter(Character)  (false jika duplikat)   |
|                  | ArrayList getAllCharacters()  (salinan)       |
|                  | int getTotalCharacters()                                 |
|                  | boolean isNameTaken(String)                              |
|                  | double getAverageLevel()  (0 bila kosong)                |

Kebutuhan Controller -> method Model (hanya ini yang dipakai):
| Kebutuhan                    | Method                              |
|------------------------------|-------------------------------------|
| Tolak nama dobel             | isNameTaken(name)                   |
| Buat karakter dari input     | new Character(name, type, level)    |
| Simpan                       | addCharacter(c)                     |
| Gambar kartu                 | getAllCharacters() + getter Character |
| Bar status: jumlah           | getTotalCharacters()                |
| Bar status: rata-rata level  | getAverageLevel()                   |

Aturan: model TIDAK mengimpor javafx.* maupun javax.swing.*.
Model v0.6 tidak diubah, kecuali menambah getAverageLevel() bila belum ada.

## 2. View / FXML (milik: Arif rahmat halawa)
Berkas: src/main/resources/com/unpri/charactermanager/view/CharacterView.fxml
fx:controller = com.unpri.charactermanager.view.CharacterController

| fx:id          | Tipe node  | Fungsi                                  |
|----------------|------------|-----------------------------------------|
| nameField      | TextField  | Input nama (onAction = #handleSave)     |
| typeCombo      | ComboBox   | Pilihan CharacterType                   |
| levelSpinner   | Spinner    | Input level                             |
| messageLabel   | Label      | Pesan error / sukses                    |
| cardsBox       | VBox       | Wadah kartu karakter                    |
| countLabel     | Label      | Jumlah karakter                         |
| avgLevelLabel  | Label      | Rata-rata level                         |
| statusLabel    | Label      | Ringkasan status di bar bawah           |

| Tombol | onAction       |
|--------|----------------|
| Simpan | #handleSave    |
| Reset  | #handleReset   |

## 3. Controller (milik: Arif rahmat halawa)
Class: com.unpri.charactermanager.view.CharacterController

| Method                           | Keterangan                                   |
|----------------------------------|----------------------------------------------|
| initialize()                     | Isi typeCombo, atur Spinner                  |
| setManager(CharacterManager)     | Dipanggil oleh CharacterManagerApp           |
| handleSave()                     | Baca input -> Model -> refreshList()         |
| handleReset()                    | Kosongkan input dan pesan                    |
| refreshList()                    | Bangun ulang kartu + countLabel + avgLevelLabel |

## 4. Aturan Perubahan
- Mengubah nama fx:id / method WAJIB lewat PR yang di-approve ketiga anggota.
- PR yang mengubah kontrak diberi label "contract".
2️⃣ README.md — Dokumentasi Kelompok
Isi bagian ini sebelum pengumpulan. Penilaian akan membaca README lebih dulu, jadi tulis dengan rapi. Letakkan gambar di folder docs/ dan tautkan dengan sintaks Markdown.

# Character Manager FX v0.7 — Kelompok [Kode Kelompok]

Migrasi Character Manager dari Swing (v0.6) ke JavaFX + FXML (v0.7).
Mata Kuliah Java Visual (SIH-6406) · UNPRI Prodi Sistem Informasi.

## Anggota dan Peran
| Nama | NIM | Peran | Username GitHub | Branch |
|------|-----|-------|-----------------|--------|
| [Nama 1] | [NIM] | Model Manager      | [username] | feature/model |
| [Nama 2] | [NIM] | View Manager       | [username] | feature/view |
| [Nama 3] | [NIM] | Controller Manager | [username] | feature/controller |

## Teknologi
Java 17 · JavaFX 21 · Maven · Scene Builder · VS Code

## Cara Menjalankan
    git clone [url-repo]
    cd [nama-repo]
    mvn javafx:run

## Struktur Project
    src/main/java/com/unpri/charactermanager/
      CharacterManagerApp.java
      model/       (Model Manager)
      view/        (CharacterController — Controller Manager)
    src/main/resources/com/unpri/charactermanager/view/
      CharacterView.fxml   (View Manager)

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
| 1  | Nama kosong   | Pesan "Nama wajib diisi" | [isi] | Model / Controller |
| 2  | Level 0       | Pesan level tidak valid  | [isi] | [isi] |
| ...| ...           | ...                      | ...   | ...   |
| 10 | [kasus sendiri] | [isi]                  | [isi] | [isi] |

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