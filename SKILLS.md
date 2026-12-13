---
name: tulis-catatan-tufte
description: Panduan bagi Antigravity (agy) untuk menambahkan catatan kuliah, jalur matematis, atau bank soal baru ke buku web Tufte Tugas_Kuliah tanpa mengubah gaya web, struktur, maupun catatan yang sudah ada.
---

# Skill: Menulis Catatan Baru (`Tugas_Kuliah`)

Gunakan panduan ini setiap kali pengguna meminta pembuatan catatan kuliah, penurunan matematis, atau latihan soal baru di repositori ini.

## 1. Aturan Ketat (Wajib Dipatuhi)

- **JANGAN UBAH GAYA & TATA LETAK WEB:** Dilarang mengedit `styles/` (`tufte-light.scss`, `tufte-dark.scss`, `tufte-common.css`, `toc-scrollspy.html`), `index.qmd`, `.github/workflows/publish.yml`, atau `.gitignore` (kecuali diminta secara eksplisit).
- **JANGAN UBAH CATATAN LAIN:** Dilarang mengedit, memindahkan, atau menghapus berkas `.qmd`/`.md` yang sudah ada.
- **JANGAN OVERRIDE TEMA DI FRONTMATTER:** Pada berkas `.qmd` baru, **dilarang** menuliskan `theme:`, `css:`, `toc-location:`, `embed-resources:`, atau blok `<style>` inline — seluruh gaya Tufte, dark mode, 2 sidebar, dan ScrollSpy sudah diatur global di `_quarto.yml` dan `_metadata.yml`.
- **JANGAN PAKAI `<svg>` INLINE:** Pandoc/LaTeX akan menghilangkan `<svg>` inline saat ekspor PDF. Jika catatan membutuhkan diagram vektor:
  1. Simpan berkas `.svg` di `<folder-matkul>/assets/figures/fig_<nama>.svg`.
  2. Konversi juga ke `.pdf` di folder yang sama (`inkscape <file>.svg --export-type=pdf --export-filename=<file>.pdf`).
  3. Tambahkan di frontmatter `.qmd`:
     ```yaml
     format:
       html:
         default-image-extension: svg
       pdf:
         default-image-extension: pdf
     ```
  4. Panggil gambar tanpa ekstensi: `![Keterangan.](../assets/figures/fig_<nama>){fig-align="center"}`.
- **SINTAKS MATEMATIKA AMAN LATEX:** Gunakan `$...$` dan `$$...$$` standar. Hindari macro MathJax yang tidak dikenal LuaLaTeX seperti `\gt` atau `\lt` (gunakan `>` dan `<`), serta hindari karakter matematika Unicode mentah (seperti `𝛿`, `𝜇`) di luar mode matematika.

---

## 2. Struktur Folder & Penamaan Berkas

Pilih folder mata kuliah yang sesuai:
- `01-aljabar-lie/`
- `02-eldin/`
- `03-meklas/`
- `04-qft/`

Jika mata kuliah belum ada, buat folder baru `05-<nama-matkul>/` dengan sub-folder `materi/`, `latihan-soal/`, `slide/`, `assets/figures/`, dan salin `_metadata.yml` (`author: "Alief Hisyam"`, `lang: id`).

**Penempatan & Penamaan:**
- Materi/penurunan teori → `<matkul>/materi/NN-topik-singkat.qmd`
- Jalur/pendekatan matematis khusus → `<matkul>/02-jalur-.../NN-nama-jalur.qmd`
- Bank soal & pembahasan → `<matkul>/latihan-soal/NN-topik-soal.qmd`
- Gunakan prefiks dua digit berurutan (`01-`, `02-`, `03-`, ...) dan huruf kecil *kebab-case*.

---

## 3. Alur Pembuatan Catatan Baru

1. **Cek nomor urut terakhir** di folder tujuan agar penamaan berkas berurutan.
2. **Gunakan kerangka `templates/catatan.qmd`**:
   - YAML frontmatter minimal:
     ```yaml
     ---
     title: "Judul Catatan"
     subtitle: "Subjudul singkat"
     ---
     ```
   - Gunakan komponen gaya Tufte yang sudah didukung CSS:
     - Catatan pinggir (*margin note*):
       ```markdown
       ::: {.column-margin}
       Penjelasan singkat, konvensi tanda, atau referensi halaman buku.
       :::
       ```
     - Kotak rumus utama: `::: {.math-box} ... :::`
     - Kotak intisari: `::: {.takeaway-box} ... :::`
3. **Daftarkan di `_quarto.yml`** (hanya **menambahkan** entri baru tanpa mengubah entri lain):
   - Tambahkan path berkas di `project.render`.
   - Tambahkan `- text: "Judul Singkat"` dan `href: <path-berkas>` di `website.sidebar.contents` pada mata kuliah & sub-bagian (*Materi* / *Latihan Soal* / *Slide Presentasi*) yang sesuai.
4. **Verifikasi Render**:
   - Jalankan `quarto render <path-file-baru>` (HTML & PDF) untuk memastikan tidak ada error kompilasi LaTeX maupun broken link, tanpa harus merender ulang seluruh proyek jika tidak diperlukan.
   - Laporkan lokasi berkas baru, entri `_quarto.yml` yang ditambahkan, dan hasil verifikasi `quarto render`.
