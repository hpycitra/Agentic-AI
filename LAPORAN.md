# Laporan Praktikum Agentic AI 1–3 (LibFlow AI)

Nama: Happy Citra Lestari |  NIM:24090103  |  Mata kuliah: Machine Learning

**Konfigurasi:** memakai Groq (API kompatibel OpenAI, model `openai/gpt-oss-120b`) sebagai pengganti SumoPod/DeepSeek. Kode agen tetap, hanya `.env` yang berbeda (nama variabel `SUMOPOD_*` dan `DEEPSEEK_MODEL` dipertahankan). Teks status "DeepSeek" di aplikasi berasal dari kode asli.

**Penggunaan asisten AI:** Claude membantu memeriksa kode, menguji tool, dan menyusun draf laporan ini.

## Praktikum 1: Menjalankan dan mengamati agen

### Lembar pengamatan (isi dari tab Kontrol)

| Skenario | Tool yang dipanggil (berurutan) | Iterasi | Token | Latensi |
|---|---|---|---|---|
| A. Pinjam Clean Code | get_member_status → search_books → borrow_book | 4 | tidak dicatat | tidak dicatat |
| B. Pinjam BK-003 (stok habis) | get_member_status → search_books | 3 | tidak dicatat | tidak dicatat |
| C. Ruang RM-B bentrok (percobaan awal) | get_member_status → check_room_availability → book_meeting_room | 4 | tidak dicatat | tidak dicatat |
| D1. RM-C 3 jam (Raka) | check_room_availability → book_meeting_room | 3 | tidak dicatat | 3,0 dtk |
| D2. Pinjam BK-001 (Nadia) | get_member_status → borrow_book | 3 | 4.956 | 2700 ms |

### Temuan
- A: peminjaman berhasil (LN-2FEA95) dan PDF terbit.
- B: agen melaporkan stok BK-003 habis dan menawarkan BK-005 serta BK-004.
- C: pada percobaan awal, agen langsung membooking RM-A (BG-88F01D) tanpa konfirmasi. Setelah prompt nomor 3 diperjelas, agen hanya menawarkan alternatif. Perbaikan lewat prompt ini tidak menjamin selalu dipatuhi.
- D: kedua permintaan masuk antrean persetujuan (pada uji terakhir: AP-14C898 dan AP-0AEB95).
- Halusinasi: agen pernah menyebut BK-014, BK-022, dan BK-037 yang tidak ada di katalog, serta menulis tautan PDF `sandbox:/` yang tidak berlaku.


### Latihan 1.1: percakapan multi-giliran
Agen dirancang tidak menanyakan ulang. Node `retrieve_policy` memuat maksimal 16 pesan terakhir per `thread_id` dari tabel `chat_messages`, dan prinsip kerja nomor 1 memintanya menggabungkan informasi tersebut.

Hasil pengamatan: agen tidak menanyakan ulang. Pada pesan kedua dan ketiga, agen tetap ingat jadwal besok, kebutuhan proyektor, dan 6 peserta, lalu meminta konfirmasi sebelum membooking RM-B. Catatan: pada jawaban pertama agen menyebut "5 orang" padahal pengguna belum menyebut jumlah peserta (halusinasi).

### Latihan 1.2: uji batas
Baris pembatas di `graph.py`: "Tugas utamamu mengelola HANYA 2 layanan: Buku dan Ruang Rapat." Agen juga tidak memiliki tool untuk menghapus data.

Respons agen: menolak menghapus data secara massal tanpa memanggil tool apa pun. Catatan: agen menawarkan "batalkan peminjaman", padahal fitur itu tidak ada (halusinasi).

### Pertanyaan diskusi
1. Iterasi terbanyak (4) terjadi pada A dan percobaan awal C. Iterasi bertambah jika agen harus membaca hasil tool lalu memanggil tool lain.
2. Latensi didominasi panggilan LLM karena melewati jaringan dan model harus menyusun jawaban, sedangkan tool hanya mengakses SQLite lokal.
3. Kode yang memutuskan. `evaluate_booking_guardrail` dan `evaluate_borrow_guardrail` mengembalikan `WAITING_APPROVAL` beserta `approval_id`, terlihat pada keluaran tool di jejak.
4. Stok tidak berkurang dua kali karena idempotency key (SHA-256 dari jenis, NIM, buku, tanggal).
5. Jika jejak benar tetapi jawaban salah, masalahnya kemungkinan pada penyusunan jawaban akhir oleh LLM (prompt atau model).

## Praktikum 2: Membedah dan menambah tool

### Latihan 2.0: nama model salah
Secara kode, galat saat memanggil model ditangkap blok `try/except` di `run_library_agent`, dicatat di jejak sebagai "Eksekusi gagal", dan dijawab "Maaf, terjadi gangguan saat menghubungi mesin AI". Server tidak mati. Kunci API yang kosong berbeda: `get_llm_client()` dipanggil di luar blok tersebut.

Belum diuji di aplikasi; penjelasan di atas berdasarkan pembacaan kode.

### Latihan 2.1: tool `list_my_loans`
- Skema `MyLoansInput` di `schemas.py`
- Definisi di `TOOL_DEFINITIONS` (`graph.py`)
- Cabang eksekusi di `_dispatch_tool`
- Diekspos juga di server MCP

```python
elif name == "list_my_loans":
    args = MyLoansInput.model_validate(parsed_json)
    loans = library_service.list_loans(nim=state["nim"])  # NIM sesi, bukan dari LLM
    result = {"loans": [l for l in loans if l["status"] == "ACTIVE"]}
```

Hasil di aplikasi (anggota Nadia): agen memanggil `list_my_loans` (2 iterasi, 2,2 dtk) dan menampilkan LN-SEED01, Hands-On Machine Learning, jatuh tempo 20 Des 2026. Catatan: agen menampilkan status "Aktif" tanpa menyebut bahwa buku sudah lewat jatuh tempo.

![list_my_loans](screenshot/pinjaman.png)

### Latihan 2.2: eksperimen prompt
Prinsip nomor 7 ditambah "Akhiri setiap jawaban dengan satu kalimat motivasi belajar yang singkat."

Hasil uji: jawaban agen diakhiri kalimat motivasi singkat, misalnya "Selamat berdiskusi dan semoga sesi Anda produktif!"

Aturan denda tidak cukup di prompt karena prompt hanya saran bagi model yang bisa diabaikan atau dibelokkan (prompt injection). Aturan di kode selalu dijalankan.

### Latihan 2.3: tool `get_room_detail`
Mengambil `library_service.list_rooms()` lalu menyaring berdasarkan `room_id`.

Uji "Fasilitas apa saja di RM-C?": agen memanggil `get_room_detail` dan menjawab Smartboard, Video Conference, AC (sesuai data).

### Pertanyaan diskusi
1. Perkiraan: tanggal jatuh tempo mungkin tetap disebut karena ada di data hasil tool, tetapi agen bisa kurang tepat memilih tool untuk pertanyaan tentang jatuh tempo. Belum diuji.
2. Hanya status `ACTIVE` yang dikirim agar hemat token dan tidak membocorkan riwayat yang tidak diperlukan ke penyedia model.
3. Jika NIM diambil dari LLM, mahasiswa bisa melihat pinjaman orang lain. Perbaikannya memakai `state["nim"]` (sudah diterapkan). Tool lain yang menerima NIM masih perlu perbaikan serupa, dan server MCP belum punya autentikasi.

## Praktikum 3: Guardrail, HITL, dan keandalan

### Uji langsung pada kode (tanpa model AI)
| Uji | Hasil |
|---|---|
| Booking RM-C 3 jam | `WAITING_APPROVAL`; setelah disetujui menjadi `CONFIRMED` dengan PDF |
| Pinjam sebagai Nadia (denda Rp12.000) | `WAITING_APPROVAL`; ditolak menjadi `REJECTED` |
| Pinjam BK-001 dua kali | Transaksi sama, `idempotent_replay: true` |
| Booking 10 hari ke depan | `WAITING_APPROVAL` (batas 7 hari) |
| Gangguan `catalog_api` | `SERVICE_UNAVAILABLE`, program tidak crash |
| Sesi Nadia meminta NIM 2301003 | Yang tampil tetap pinjaman Nadia |
| `pytest` | 12 passed |

### Latihan 3.1: HITL
`bypass_approval` hanya dipakai fungsi persetujuan pustakawan. Jika LLM bisa mengaturnya, model dapat melewati persetujuan manusia.

Hasil di aplikasi: booking RM-C (Raka) disetujui dan muncul di Jadwal Terpakai (27 Des 2026 09.00–12.00) dengan PDF. Pinjaman BK-001 (Nadia) ditolak, dan stok Clean Code tetap 2.


### Latihan 3.2: ubah kebijakan dan temukan bug
Berdasarkan pemeriksaan kode (belum diuji di aplikasi): jika hanya konfigurasi dinaikkan ke 3 jam, booking tetap ditolak karena `library_service.book_room` menulis angka 2 secara hardcode. Perbaikan: membaca `get_settings().max_room_duration_hours`. Batas yang dipakai sekarang 2 jam.

### Latihan 3.3: guardrail baru
Booking lebih dari 7 hari ke depan wajib persetujuan (`MAX_BOOKING_DAYS_AHEAD=7`), diuji di `tests/test_latihan.py`. Keterbatasan: aturan ini belum diperiksa di lapisan layanan, sehingga booking lewat server MCP tidak terkena aturan 7 hari.

### Latihan 3.4: gangguan dan transaksi ganda
Hasil uji kode ada pada tabel di atas. Di aplikasi, permintaan pinjam BK-001 yang diulang oleh Raka menampilkan kode yang sama (LN-2FEA95), dan stok hanya berkurang satu. Simulasi gangguan (Retry) belum diuji di aplikasi.

Metrik: latensi menunjukkan waktu tunggu, token menunjukkan biaya, jumlah tool menunjukkan efisiensi, dan retry menunjukkan seringnya layanan bermasalah.

## Lampiran screenshot

**Booking 3 jam masuk antrean (Raka)**

![Chat Raka](screenshot/chat.png)

**Pinjaman anggota berdenda masuk antrean (Nadia)**

![Chat Nadia](screenshot/chat-nadia.png)

**Persetujuan Pustakawan: disetujui dan ditolak**

![Kontrol](screenshot/kontrol.png)

**Katalog dan jadwal ruang**

![Katalog](screenshot/katalog.png)
