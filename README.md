# Dashboard Node-RED untuk Kontrol Relay dan Monitoring Suhu

Penugasan Individu (Proyek Mini) - Pertemuan 10: Kontrol Jarak Jauh (Web/Mobile)

| | |
|---|---|
| **Nama** | Siti Azizah Salsabila |
| **NIM** | 2410020025 |
| **Kelas** | 5A SI Reg BJB |
| **Mata Kuliah** | Pemrograman Internet of Things (SIF1502) |
| **Dosen** | Ahmadi, M.Kom |
| **Program Studi** | Sistem Informasi - Fakultas Teknologi Informasi |

## Deskripsi

Sistem kontrol jarak jauh berbasis MQTT dengan komunikasi dua arah:

- **Uplink (monitoring):** skrip Python mensimulasikan sensor DHT22 dan mengirim suhu setiap 3 detik, lalu Node-RED menampilkannya di gauge.
- **Downlink (kontrol):** switch dan slider di dashboard Node-RED mengirim perintah ke perangkat (Python) melalui MQTT.
- **Feedback:** perangkat mengirim balik status relay dan PWM agar dashboard menampilkan kondisi aktual, bukan sekadar posisi tombol.

Python menggantikan ESP32. Relay (GPIO 26) dan LED PWM (GPIO 2) disimulasikan dengan `print` ke terminal.

## Arsitektur

```
Python (iot_device.py)  <-->  Mosquitto (localhost:1883)  <-->  Node-RED Dashboard
```

## Topik MQTT

| Fungsi | Topik | Arah | Payload |
|---|---|---|---|
| Suhu | `iot/2410020025/sensor/suhu` | Python -> Node-RED | angka (mis. `27.34`) |
| Kontrol relay | `iot/2410020025/aktuator/relay` | Node-RED -> Python | `ON` / `OFF` |
| Kontrol PWM | `iot/2410020025/aktuator/pwm` | Node-RED -> Python | `0` - `255` |
| Status relay | `iot/2410020025/status/relay` | Python -> Node-RED | `ON` / `OFF` |
| Status PWM | `iot/2410020025/status/pwm` | Python -> Node-RED | `0` - `255` |

## Isi Repositori

| File | Keterangan |
|---|---|
| `flows_pertemuan10_2410020025.json` | Hasil ekspor flow Node-RED |
| `iot_device.py` | Kode Python pengganti ESP32 |
| `screenshot_dashboard.png` | Screenshot dashboard yang berjalan |
| `video_demo.mp4` | Video demo kontrol dari dashboard ke perangkat (maks. 60 detik) |

## Kebutuhan

- Python 3 dan library `paho-mqtt`
- Mosquitto (broker MQTT lokal)
- Node.js dan Node-RED dengan palet `node-red-dashboard`

## Cara Menjalankan

1. **Jalankan Mosquitto.** Pastikan `allow_anonymous true` pada `mosquitto.conf`.
   ```
   mosquitto -v
   ```
2. **Instal library Python.**
   ```
   pip install paho-mqtt
   ```
3. **Jalankan Node-RED**, lalu import `flows_pertemuan10_2410020025.json` (Menu -> Import -> pilih file) dan klik **Deploy**.
4. **Jalankan perangkat Python.**
   ```
   python iot_device.py
   ```
5. **Buka dashboard** di `http://localhost:1880/ui`.

## Fitur Dashboard

- **Gauge Suhu (0-50 °C):** menampilkan suhu dari Python, diperbarui setiap 3 detik.
- **Switch Relay:** mengirim `ON`/`OFF` ke relay GPIO 26.
- **Slider PWM (0-255):** mengatur kecerahan LED GPIO 2. Nilai dikirim saat slider dilepas.
- **Status Relay dan Status PWM:** menampilkan feedback aktual dari perangkat.

## Pengujian

Pantau semua topik dengan:

```
mosquitto_sub -h localhost -t "iot/2410020025/#" -v
```

| Uji | Aksi | Hasil yang diharapkan |
|---|---|---|
| Monitoring | Jalankan `iot_device.py` | Muncul `.../sensor/suhu <nilai>` tiap 3 detik, gauge bergerak |
| Kontrol relay | Klik switch Relay | Terminal Python: `Relay GPIO 26: ON`; Status Relay berubah menjadi `ON` |
| Kontrol PWM | Geser slider lalu lepas | Terminal Python: `PWM LED GPIO 2: <nilai>/255`; Status PWM berubah |
| Kontrol dari luar dashboard | `mosquitto_pub -h localhost -t "iot/2410020025/aktuator/relay" -m "OFF"` | Relay `OFF`, dashboard ikut sinkron |
| Perintah tidak valid | `mosquitto_pub -h localhost -t "iot/2410020025/aktuator/relay" -m "BLAH"` | Muncul peringatan, status tidak berubah |

## Screenshot
"D:\KULIAH\SEMESTER 5\PEMROGRAMAN INTERNET OF THINGS\TUGAS\iot\Screenshot dashboard.png"

## Video Demo
"D:\KULIAH\SEMESTER 5\PEMROGRAMAN INTERNET OF THINGS\TUGAS\iot\Video Demonstrasi Kontrol Jarak Jauh.mp4"
