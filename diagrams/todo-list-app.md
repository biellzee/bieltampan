# Flowchart Aplikasi To Do List

## Alur Proses

```
mulai
  ↓
login user
  ↓
dashboard to do list
  ↓
tambah task
  ↓
input form task
  ↓
simpan task
  ↓
lihat daftar task
  ↓
pilih action
  ├─ edit task
  ├─ tandai selesai
  └─ hapus task
  ↓
update task
  ↓
lihat daftar task (updated)
  ↓
apakah ada task lagi?
  ├─ tidak → selesai
  └─ ya → kembali ke "pilih action"
```

## Fitur Utama

- **Login** - User authentication
- **Dashboard** - Tampilkan semua task
- **Tambah Task** - Input task baru
- **Edit Task** - Ubah task yang ada
- **Tandai Selesai** - Mark task as complete
- **Hapus Task** - Delete task
- **View List** - Lihat semua task dengan status

## User Flow

1. User login ke aplikasi
2. Masuk ke dashboard to do list
3. User dapat:
   - Menambah task baru
   - Melihat daftar semua task
   - Edit task
   - Tandai task sebagai selesai
   - Menghapus task
4. Kembali ke langkah 3 atau logout
