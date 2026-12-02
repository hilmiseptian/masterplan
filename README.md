# Masterplan Architecture & Development Roadmap

Sumber kebenaran lintas repository untuk arsitektur, batas domain, integrasi, workflow, fitur, roadmap, dan keputusan teknis ERP, WMS, serta TMS.

> Status: baseline awal; belum divalidasi terhadap implementasi repository aplikasi. Semua hal yang belum diketahui ditandai **TBD** dan tidak boleh dianggap sebagai keputusan.

## Tujuan dan aturan penggunaan

- Gunakan dokumen ini untuk mengevaluasi proposal modul, perubahan data, integrasi, dan roadmap lintas sistem.
- Perubahan yang memengaruhi lebih dari satu repository harus tercatat di sini dan ditautkan dari PR terkait.
- Tim aplikasi boleh menambahkan detail implementasi lokal, tetapi tidak boleh mengubah ownership domain atau kontrak lintas sistem secara diam-diam.
- Bila implementasi saat ini berbeda dari target, dokumentasikan kondisi aktual dan rencana transisinya; jangan menyamarkan perbedaan sebagai target architecture.
- Setiap keputusan besar dicatat sebagai ADR di `decisions/`, dengan status Proposed, Accepted, Superseded, atau Rejected.
- Gunakan `templates/` saat mendaftarkan sistem, fitur, workflow, milestone, atau keputusan baru.

## Cakupan sistem

| Sistem | Tanggung jawab awal | Status konfirmasi |
|---|---|---|
| ERP | Perencanaan dan administrasi operasi bisnis; cakupan modul dan batas domain TBD | Belum dikonfirmasi |
| WMS | Operasi pergudangan; proses dan batas domain TBD | Belum dikonfirmasi |
| TMS | Perencanaan/pelaksanaan transportasi; proses dan batas domain TBD | Belum dikonfirmasi |

Daftar ini adalah cakupan perencanaan, bukan klaim bahwa sistem atau kapabilitas tersebut sudah dibangun.

## Dokumen normatif

1. [Arsitektur sistem](architecture/README.md)
2. [Domain responsibility dan data ownership](domains/README.md)
3. [Arsitektur database](database/README.md)
4. [API contract dan strategi integrasi](apis/README.md)
5. [Business workflow lintas aplikasi](workflows/README.md)
6. [Feature registry](features/README.md)
7. [Roadmap dan milestone](roadmap/README.md)
8. [Technical debt dan keputusan arsitektur](decisions/README.md)

Jika ada pertentangan, ADR Accepted terbaru mengatur keputusan teknis yang dicakupnya; dokumen domain mengatur ownership; dokumen kontrak mengatur perilaku integrasi. Catat dan selesaikan konflik dengan PR dokumentasi.

## Cara mengusulkan modul baru

Sebelum implementasi, usulan minimal harus menyebutkan: masalah bisnis, sistem pemilik, domain dan data yang dimiliki/dibaca, workflow yang berubah, API/event yang diperlukan, risiko keamanan/operasi, dependensi, milestone, dan keputusan arsitektur yang dibutuhkan. Evaluasi terhadap batas domain, source of truth, idempotensi, auditability, dan kompatibilitas kontrak. Daftarkan usulan di Feature Registry dengan status Proposed; ubah ke Planned setelah dependensi dan milestone disepakati.

## Pengelolaan perubahan

- Perubahan kecil yang hanya merapikan deskripsi dapat langsung diperbarui.
- Perubahan batas domain, ownership data, pola integrasi, database lintas sistem, atau target arsitektur memerlukan ADR.
- Perubahan kontrak harus mencatat kompatibilitas, konsumen terdampak, strategi migrasi, dan tanggal penghentian versi lama bila ada.
- Jangan menaruh rahasia, kredensial, data pelanggan, atau dump produksi di repository ini.
- Pemilik dokumen, proses review, serta kebijakan versi masih TBD.

## Status informasi

**Diketahui:** ada tiga kelompok sistem dalam cakupan perencanaan: ERP, WMS, TMS. **Belum diketahui:** stack, deployment, repository aplikasi, pemilik tim, database aktual, kontrak API, skala, target tanggal, serta kapabilitas yang sudah berjalan. Konfirmasi hal-hal tersebut sebelum menetapkan baseline target.

## Struktur

- `architecture/` — konteks sistem, komponen, dan deployment.
- `domains/` — tanggung jawab domain, pemilik data, dan matriks akses.
- `database/` — batas database, model konseptual, migrasi, dan retensi.
- `apis/` — kontrak, versi, keamanan, serta pola integrasi.
- `workflows/` — proses bisnis lintas sistem.
- `features/` — inventaris fitur dan status tiap sistem.
- `roadmap/` — milestone dan dependensi.
- `decisions/` — technical debt dan Architecture Decision Records.
- `templates/` — format kontribusi konsisten.
"# masterplan" 
"# masterplan" 
"# masterplan" 
