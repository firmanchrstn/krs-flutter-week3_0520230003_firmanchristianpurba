# week3

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.\

# KRS Flutter App - Week 3

## C.1 Thinking Questions
1. **Why does each Flutter screen usually use Scaffold?**
   Scaffold menyediakan struktur dasar visual *Material Design*. Ia mengatur tata letak API standar seperti `AppBar`, `Body`, `FloatingActionButton`, dan `Drawer`. Tanpa Scaffold, elemen-elemen tersebut akan sulit diposisikan dengan benar dan latar belakang layar akan menjadi hitam default.

2. **What happens if Navigator.pop(context) is called in HomeScreen?**
   Jika `pop` dipanggil di `HomeScreen` (layar pertama dalam stack), aplikasi akan tertutup (pada Android) atau menampilkan layar kosong (blank black screen) karena tidak ada rute sebelumnya di dalam tumpukan navigasi (*navigation stack*).

3. **Are these two MaterialPageRoute implementations equivalent? Why?**
   Ya, keduanya ekuivalen.
   - `builder: (_) => KrsScreen()` adalah sintaks *arrow function* (singkat).
   - `builder: (context) { return KrsScreen(); }` adalah sintaks blok fungsi biasa.
   Keduanya sama-sama mengembalikan instance widget `KrsScreen` ke properti builder.

4. **When should a screen use StatefulWidget instead of StatelessWidget?**
   Gunakan `StatefulWidget` ketika layar memiliki data yang berubah (mutable state) selama aplikasi berjalan, seperti input form user, animasi, checkbox, atau data yang diambil dari API. Gunakan `StatelessWidget` jika tampilan layar statis dan hanya bergantung pada konfigurasi awal.

## C.2 Debugging Challenge
**Error:** Kode awal: `builder: (_) => KrsScreen,`

**Explanation:**
Error terjadi karena `builder` mengharapkan sebuah *Object* (instance dari Widget), tetapi kode tersebut hanya memberikan *Nama Kelas* (Type) saja tanpa membuatnya.

**Fix:**
Saya menambahkan tanda kurung `()` untuk membuat instance dari kelas tersebut.
Kode perbaikan: `builder: (_) => KrsScreen(),`

## C.3 Design Decision (Profile Screen)
Saya membuat **ProfileScreen** dengan widget berikut:
1. **Column:** Untuk menyusun elemen (Foto, Nama, Tombol) secara vertikal agar rapi.
2. **Container & BoxDecoration:** Untuk membuat bingkai lingkaran pada foto profil agar terlihat modern.
3. **ElevatedButton:** Untuk tombol navigasi yang jelas dan mudah ditekan (*call-to-action*).

Layout disusun menggunakan `Center` dan `MainAxisAlignment.center` agar fokus pengguna langsung tertuju ke tengah layar.

## C.4 Advanced Navigation (Bonus)
Alur navigasi telah diubah menjadi Linear Flow:
**Home -> Dashboard -> Profile -> KRS**

## Reflection (C.5)
1. **Hardest part:** Memahami konsep *Navigation Stack* (tumpukan layar) dan bagaimana data dilempar antar layar.
2. **Errors encountered:** Sempat lupa mengimpor file baru (`profile_screen.dart`) di `dashboard_screen.dart` sehingga muncul error "Undefined class".
3. **Solution:** Menambahkan `import 'package:project_name/screens/profile_screen.dart';` di bagian atas file.
4. **Remaining questions:** Bagaimana cara mengirim data spesifik (misalnya Nama Mahasiswa) dari halaman Login ke halaman Profile?
