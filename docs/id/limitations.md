# Keterbatasan MetalHunt

Dikelola oleh pengembang (lapnito.cz s.r.o.). Diverifikasi dengan data toko aplikasi pada 2026-11-27.

## Apa yang tidak bisa ditemukan MetalHunt?

MetalHunt tidak bisa menemukan emas, perak, tembaga, aluminium, atau kuningan. Magnetometer ponsel hanya bereaksi terhadap bahan feromagnetik: besi, baja, dan nikel. Halaman Google Play menyatakan bahwa tidak ada aplikasi di ponsel mana pun yang bisa menemukan logam lainnya.

## Bisakah MetalHunt menemukan rangka kayu?

Kayunya sendiri tidak. README menjelaskan bahwa kayu tidak bersifat magnetis, jadi rangka kayu hanya terlihat lewat paku, sekrup, atau pengencang baja di dalamnya.

## Apakah MetalHunt bisa mengukur kedalaman benda?

Tidak. MetalHunt mengukur kekuatan medan magnet, bukan kedalaman. Pembacaan yang kuat bisa berasal dari benda kecil di dekat permukaan atau benda besar yang lebih dalam.

## Apakah MetalHunt alat keselamatan?

Bukan. Halaman Google Play menyatakan bahwa MetalHunt bukan alat medis atau alat keselamatan, dan berbunyi: selalu pastikan dengan alat pendeteksi rangka (stud finder) yang layak sebelum Anda mengebor.

## Bisakah MetalHunt dipakai untuk mengecek kabel bertegangan?

Tidak. Kabel tembaga tidak bersifat feromagnetik, dan README sendiri menyebut pembacaan EMF hanya perkiraan dan bukan pengganti alat uji listrik (tespen) yang layak. Gunakan alat uji listrik untuk setiap pekerjaan kelistrikan.

## Kapan pembacaan MetalHunt tidak bisa diandalkan?

- Sebelum kalibrasi. Sampai aplikasi mengonfirmasi gerakan angka delapan, pembacaan bisa menunjukkan temuan di atas meja kosong.
- Di Wall Map (peta dinding) dengan gerakan yang tidak rata. Wall Map masih beta dan membagi baris berdasarkan waktu, bukan jarak.
- Dengan casing ponsel bermagnet atau magnet di dekat ponsel. README menyebut hal ini membuat sensor jenuh dan aplikasi menampilkan peringatan saturasi.
- Pada baja tahan karat (stainless). README mencantumkannya hanya kadang-kadang terdeteksi, tergantung jenisnya.
- Di sebagian ponsel Android. README menyebut akurasi magnetometer berbeda-beda antar perangkat Android.

## Bagaimana cara membaca hasil EMF Inspector?

EMF Inspector (pemeriksa medan elektromagnetik) menampilkan pembacaan medan magnet di samping rentang umum yang dipublikasikan untuk suatu peralatan. Ini adalah perbandingan, bukan penilaian kesehatan; MetalHunt bukan alat medis.

## Kapan alat lain lebih cocok?

- Sebelum mengebor: alat pendeteksi rangka yang layak, seperti kata halaman toko.
- Untuk emas, perak, atau logam non-besi lainnya: README menyarankan detektor logam pulse induction.
- Untuk kabel bertegangan: alat uji listrik.

Lihat [fitur](features.md) untuk apa yang memang bisa dilakukan aplikasi ini.
