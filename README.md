# SQA SonarTest

Proyek praktikum *Software Quality Assurance* (SQA) untuk menguji aturan kelulusan mahasiswa dan memantau kualitas kode Java. Kelas `Mahasiswa` menyimpan nama serta nilai; metode `isLulus()` mengembalikan `true` jika nilai **minimal 60**.

## Apa yang dikerjakan

- Membuat kelas `Mahasiswa` dengan `getNama()`, `getNilai()`, dan pemeriksaan kelulusan.
- Menulis empat pengujian unit menggunakan **JUnit Jupiter 5**: nilai 75 lulus, nilai 45 tidak lulus, batas 60 lulus, dan nilai 59 tidak lulus. Pengujian batas memastikan syaratnya `>= 60`.
- Menghasilkan laporan *code coverage* (cakupan kode yang dijalankan tes) dengan **JaCoCo**.
- Menyiapkan GitHub Actions untuk menjalankan `mvn clean verify` lalu memindai kode dengan **SonarCloud** pada *push* dan *pull request* ke `main`.

## Teknologi

| Komponen | Versi / peran |
| --- | --- |
| Java | 24, sesuai konfigurasi Maven |
| Maven | Build dan menjalankan pengujian |
| JUnit Jupiter | 5.9.0, pengujian unit |
| JaCoCo | 0.8.13, laporan coverage |
| SonarCloud | Analisis kualitas kode melalui GitHub Actions |

## Menjalankan secara lokal

Siapkan **JDK 24** dan **Maven**, kemudian jalankan dari direktori proyek:

```bash
git clone https://github.com/Ferroy-FS/SQA-SonarTest.git
cd SQA-SonarTest
mvn clean verify
```

Periksa laporan pengujian di `target/surefire-reports/` dan buka `target/site/jacoco/index.html` untuk melihat coverage. Laporan XML yang digunakan pemindaian SonarCloud berada di `target/site/jacoco/jacoco.xml`. Perintah `mvn clean verify` menjalankan tes dan menghasilkan laporan JaCoCo sesuai konfigurasi `pom.xml`.

## Analisis SonarCloud

Workflow berada di [`.github/workflows/sonar.yml`](.github/workflows/sonar.yml). Workflow menggunakan project key `Ferroy-FS_SQA-SonarTest`, organisasi `ferroy-fs`, dan secret GitHub Actions bernama `SONAR_TOKEN`. Pemindaian membutuhkan project SonarCloud yang sesuai dan secret tersebut tersedia di pengaturan repositori; tanpa itu, analisis tidak dapat diautentikasi.

## Struktur utama

```text
pom.xml
.github/workflows/sonar.yml
src/main/java/com/praktikum/mahasiswatest/Mahasiswa.java
src/test/java/com/praktikum/mahasiswatest/MahasiswaTest.java
```

Direktori `target/` berisi hasil build dan laporan yang pernah dihasilkan. Jalankan kembali `mvn clean verify` untuk memperoleh hasil pengujian terbaru.
