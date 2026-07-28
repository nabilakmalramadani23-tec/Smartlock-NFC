# Smartlock NFC

Aplikasi Flutter untuk membuka smart lock melalui kartu NFC yang telah
terdaftar. Setelah UID kartu cocok, aplikasi mengirim perintah `UNLOCK` ke
ESP32 melalui MQTT TLS (HiveMQ Cloud). ESP32 kemudian mengaktifkan driver
solenoid selama 3 detik.

## Fitur

- Splash screen Smart Lock tanpa logo Flutter bawaan
- Daftar, pindai, beri nama, dan hapus kartu NFC
- Penyimpanan daftar kartu secara lokal
- Validasi UID sebelum membuka kunci
- Status koneksi MQTT pada halaman utama
- MQTT terenkripsi TLS pada port 8883
- Firmware ESP32 dengan reconnect Wi-Fi/MQTT non-blocking
- Pulsa solenoid otomatis selama 3 detik

## Alur sistem

```text
Kartu NFC -> Ponsel Android -> Flutter -> HiveMQ Cloud
                                         |
                                         v
                             ESP32 -> Driver MOSFET -> Solenoid
```

## Struktur penting

```text
smartlock_nfc/
├── android/                         Konfigurasi aplikasi Android
├── assets/images/                   Gambar splash screen
├── esp32/smartlock_mqtt_receiver/   Firmware ESP32
├── lib/
│   ├── config/                      Template konfigurasi MQTT
│   ├── models/                      Model kartu
│   ├── screens/                     Halaman utama dan daftar kartu
│   └── services/                    NFC, MQTT, dan penyimpanan lokal
├── test/                            Pengujian Flutter
├── tool/mqtt_diagnostic.dart        Tes koneksi HiveMQ
└── pubspec.yaml                     Dependency Flutter
```

## Kebutuhan

- Flutter SDK dan Android SDK
- VS Code dengan ekstensi Flutter dan Dart
- Ponsel Android yang mendukung NFC
- ESP32
- Driver MOSFET D4184 atau driver solenoid sejenis
- Solenoid 5 V dan catu daya 5 V yang memadai
- Akun/cluster HiveMQ Cloud
- Arduino IDE dengan board ESP32 dan library `PubSubClient`

> Jangan memberi daya solenoid langsung dari pin ESP32. Gunakan driver MOSFET,
> satukan GND ESP32 dengan GND catu daya, dan gunakan diode flyback bila modul
> driver belum memilikinya.

## 1. Menyiapkan aplikasi Flutter

Jalankan dari terminal PowerShell di folder proyek:

```powershell
Copy-Item .\lib\config\mqtt_config.example.dart .\lib\config\mqtt_config.dart
flutter pub get
```

Buka `lib/config/mqtt_config.dart`, lalu isi:

```dart
static const String host = 'alamat-cluster-anda.s1.eu.hivemq.cloud';
static const int port = 8883;
static const String username = 'username-anda';
static const String password = 'password-anda';
```

Nilai berikut harus sama pada Flutter dan ESP32:

```text
Topic   : smartlock/LOCK-LAB-01/command
Payload : UNLOCK
```

File `mqtt_config.dart` sudah masuk `.gitignore`, sehingga credential tidak
ikut terunggah ke GitHub.

## 2. Menyiapkan firmware ESP32

Salin template credential:

```powershell
Copy-Item `
  .\esp32\smartlock_mqtt_receiver\secrets.example.h `
  .\esp32\smartlock_mqtt_receiver\secrets.h
```

Buka `secrets.h`, lalu isi SSID, password Wi-Fi, host, username, dan password
HiveMQ. Buka
`esp32/smartlock_mqtt_receiver/smartlock_mqtt_receiver.ino` di Arduino IDE,
pilih board serta port ESP32, kemudian unggah.

Firmware sudah berisi root CA publik untuk koneksi TLS. Jangan mengganti
`tlsClient.setCACert(...)` dengan `setInsecure()` pada penggunaan nyata.

### Pin dan logika solenoid

Konfigurasi bawaan:

```cpp
const uint8_t SOLENOID_PIN = 5;
const uint8_t SOLENOID_ACTIVE_LEVEL = HIGH;
const uint8_t SOLENOID_INACTIVE_LEVEL = LOW;
```

Untuk D4184 active-high, pertahankan nilai tersebut. Jika driver Anda
active-low, tukar menjadi:

```cpp
const uint8_t SOLENOID_ACTIVE_LEVEL = LOW;
const uint8_t SOLENOID_INACTIVE_LEVEL = HIGH;
```

Tegangan solenoid 5 V tidak menentukan logika `HIGH/LOW`. Tegangan 5 V berasal
dari catu daya solenoid; pin ESP32 hanya memberikan sinyal kontrol 3,3 V ke
driver.

## 3. Menjalankan pada ponsel NFC

1. Aktifkan mode pengembang dan USB debugging pada ponsel.
2. Hubungkan ponsel dengan kabel data dan izinkan USB debugging.
3. Aktifkan NFC pada pengaturan ponsel.
4. Periksa perangkat:

   ```powershell
   flutter devices
   ```

5. Jalankan:

   ```powershell
   flutter run
   ```

6. Masuk ke **Daftar Kartu**, tekan tombol pindai, tempelkan kartu NFC, isi
   nama kartu, lalu simpan.
7. Kembali ke menu utama dan pindai kartu terdaftar untuk mengirim `UNLOCK`.

Emulator Android dapat menampilkan UI, tetapi umumnya tidak dapat membaca kartu
NFC fisik. Pengujian NFC perlu ponsel asli.

## 4. Menguji MQTT tanpa aplikasi

Di HiveMQ Web Client, hubungkan memakai TLS, lalu publish:

```text
Topic   : smartlock/LOCK-LAB-01/command
Payload : UNLOCK
QoS     : 1
Retain  : false
```

Anda juga dapat menguji konfigurasi Flutter:

```powershell
dart run tool/mqtt_diagnostic.dart
```

Jika web client dapat membuka solenoid tetapi aplikasi menampilkan MQTT
terputus, periksa host, port 8883, username/password, akses internet, serta
pastikan topic sama persis dan tidak ada spasi tambahan.

## 5. Validasi dan membuat APK

```powershell
flutter analyze
flutter test
flutter build apk --release
```

APK release berada di:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## 6. Mengunggah ke GitHub

Buat repository kosong di GitHub, lalu jalankan:

```powershell
git init
git add .
git commit -m "Initial Smartlock NFC project"
git branch -M main
git remote add origin https://github.com/USERNAME/smartlock_nfc.git
git push -u origin main
```

Sebelum `git push`, periksa:

```powershell
git status
git ls-files
```

Pastikan `mqtt_config.dart`, `secrets.h`, `local.properties`, keystore, dan
folder `build` tidak muncul dalam daftar file Git.

## Catatan keamanan

Proyek ini adalah prototipe. UID NFC dapat disalin pada sebagian jenis kartu,
jadi jangan menjadikannya satu-satunya faktor untuk keamanan tinggi. Untuk
produksi, gunakan autentikasi yang lebih kuat, ACL topic HiveMQ, rotasi
credential, audit log, pembatasan percobaan, dan mekanisme pembukaan darurat.
