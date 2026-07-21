# Flowchart To-Do List Website

```mermaid
graph TD
    A[User Buka Website] --> B{Login?}
    B -->|Belum Login| C[Tampilkan Form Login]
    C --> D{Valid?}
    D -->|Tidak| E[Tampilkan Error]
    E --> C
    D -->|Ya| F[Login Berhasil]
    B -->|Sudah Login| F
    
    F --> G[Dashboard To-Do List]
    G --> H{Pilih Aksi}
    
    H -->|Lihat Daftar| I[Tampilkan Semua Task]
    I --> J{Filter/Sort?}
    J -->|Ya| K[Terapkan Filter]
    K --> I
    J -->|Tidak| H
    
    H -->|Tambah Task| L[Buka Form Tambah]
    L --> M[Input Judul & Deskripsi]
    M --> N[Set Tanggal Deadline]
    N --> O[Simpan Task]
    O --> P[Task Ditambahkan ke List]
    P --> I
    
    H -->|Edit Task| Q[Pilih Task dari List]
    Q --> R[Buka Form Edit]
    R --> S[Ubah Judul/Deskripsi]
    S --> T[Update Deadline]
    T --> U[Simpan Perubahan]
    U --> I
    
    H -->|Tandai Selesai| V[Pilih Task]
    V --> W[Ubah Status ke Selesai]
    W --> I
    
    H -->|Hapus Task| X[Pilih Task]
    X --> Y{Konfirmasi?}
    Y -->|Ya| Z[Hapus Task]
    Z --> I
    Y -->|Tidak| H
    
    H -->|Logout| AA[Hapus Session]
    AA --> AB[Kembali ke Login]
    AB --> C
```
