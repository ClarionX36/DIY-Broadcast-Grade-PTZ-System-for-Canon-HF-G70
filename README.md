# DIY Broadcast-Grade PTZ System for Canon HF G70

Sistem kontroler & kepala kamera **PTZ (Pan-Tilt-Zoom)** DIY berbasis **ESP32** yang dirancang khusus untuk camcorder **Canon VIXIA / LEGRIA HF G70** (dan kamera lain yang mendukung protokol LANC 2.5mm). Sistem ini menggabungkan presisi gerakan motor stepper, kontrol taktis berbasis *toggle switch*, dukungan *multi-camera*, serta konektivitas ganda (Wireless & Wired Daisy-Chain).

---

## Fitur Utama

1. **Dual-Mode Connectivity (Wireless & Wired Daisy-Chain):**
   - **Wireless:** Menggunakan protokol **ESP-NOW** (2.4 GHz peer-to-peer, latensi `< 10 ms`) dengan dukungan soket antena eksternal (U.FL/IPEX) untuk jangkauan jauh.
   - **Wired (Anti-Interferensi):** Menggunakan bus **RS485** via kabel LAN (CAT5e/CAT6) dengan topologi **Daisy-Chain** (`IN` / `OUT` di setiap Unit Head) sehingga cukup menarik satu jalur kabel utama dari meja operator ke kamera terjauh, lalu disambung berantai ke unit kamera di sekitarnya.
2. **Kontrol Taktis 5x Toggle Switch (1-0-1 Spring / Momentary):**
   - Bebas dari masalah *stick drift* yang sering terjadi pada joystick analog.
   - Pengaturan kecepatan terpisah antara **Pan/Tilt (`PT Speed`)** dan **Zoom (`Z Speed`)**.
   - Nilai kecepatan disimpan secara independen di memori per masing-masing kamera (`CAM 1` s/d `CAM 4+`).
3. **Multi-Device Switching & Dynamic Pairing:**
   - Mengendalikan beberapa Unit Head secara bergantian dari satu meja kontroler.
   - Pengalamatan perangkat menggunakan **MAC Address** asli ESP32 yang didaftarkan melalui tombol **Pairing** (disimpan di memori NVS/Flash Controller) tanpa perlu *hardcode* ulang atau memasang DIP switch fisik pada Unit Head.
4. **Preset Movement (Pan, Tilt, & Zoom):**
   - Menyimpan dan memanggil posisi kamera secara presisi menggunakan penghitungan langkah (*step*) motor stepper dan kurva akselerasi/deselerasi yang halus (`AccelStepper`).
   - Dilengkapi tombol khusus **`SET`** untuk menyimpan preset (`SET` + `P1..P4`) guna mencegah tertimpanya posisi secara tidak sengaja saat acara *live*.
5. **Full PoE Powered (Unit Head):**
   - Unit Head ditenagai sepenuhnya melalui **PoE (Power over Ethernet)** menggunakan *Active PoE Splitter* (48V ke 12V) untuk menyuplai motor stepper dan mikrokontroler.

---

## Arsitektur Sistem

```text
[MEJA OPERATOR / CONTROLLER]
 ├── ESP32-S3 (U.FL External Antenna)
 ├── 5x Toggle 1-0-1 Spring (Pan, Tilt, Zoom, PT Speed, Z Speed)
 ├── Tombol CAM 1-4, Preset P1-P4, SET (Store), REC
 ├── Saklar Mode (Wireless ESP-NOW / Wired RS485)
 └── Layar OLED I2C 1.3"
        │
        ├─── (Wireless: ESP-NOW 2.4GHz) ─────────────────────┐
        │                                                    ▼
        └─── (Wired: Bus RS485 A/B) ───► [UNIT HEAD 1] ══► [UNIT HEAD 2] ══► [UNIT HEAD N]
                                          (PoE Powered)     (PoE Powered)     (PoE Powered)
```

---

## Daftar Komponen (Bill of Materials)

### 1. Unit Kontroler (Meja Operator — 1 Unit)
| Komponen | Spesifikasi | Jumlah |
| :--- | :--- | :---: |
| Mikrokontroler | **ESP32-S3 DevKitC-1** (versi konektor antena eksternal U.FL) | 1 |
| Antena Eksternal | Antena 2.4 GHz Omni (5dBi–8dBi) + kabel pigtail U.FL to SMA | 1 |
| Saklar Arah & Speed | **Toggle Switch 1-0-1 Momentary (Spring Return / ON-OFF-ON)** | 5 |
| Saklar Mode Koneksi | Toggle Switch 2-Posisi (`ON-OFF`) untuk Wired / Wireless | 1 |
| Tombol Kontrol | Push Button Tactile (`CAM 1–4`, `P1–P4`, `SET`, `REC`) | 10 |
| Layar Status | OLED Display 0.96" atau 1.3" I2C (SSD1306 / SH1106) | 1 |
| Modul Kabel | Modul TTL to RS485 (**MAX485**) + Soket RJ45 | 1 |
| Power Supply | Adaptor / USB-C 5V | 1 |

### 2. Unit Head Kamera (Penerima — 1 Set per Kamera)
| Komponen | Spesifikasi | Jumlah |
| :--- | :--- | :---: |
| Mikrokontroler | **ESP32 DevKit** (versi soket antena eksternal U.FL) | 1 |
| Antena Eksternal | Antena 2.4 GHz Omni + kabel pigtail U.FL to SMA | 1 |
| Motor Penggerak | **Motor Stepper NEMA 17** (Torsi min. 40 Ncm + Gearbox/Pulley) | 2 |
| Driver Motor | **TMC2209 Silent Stepper Driver** (StealthChop mode) | 2 |
| Sensor Kalibrasi | Limit Switch (Microswitch) untuk *Homing* Pan & Tilt | 2 |
| Modul Kabel & Daisy-Chain | Modul **MAX485** + **2x Soket RJ45** (`RS485 IN` & `RS485 OUT`) + Saklar Terminasi `120Ω` | 1 set |
| Manajemen Daya (PoE) | **Active PoE Splitter** (IEEE 802.3af/at 48V $\rightarrow$ 12V DC, min. 2A) | 1 |
| Step-Down Regulator | DC-DC Buck Converter **12V ke 5V** (LM2596 / MP1584) untuk ESP32 | 1 |
| Antarmuka LANC | Jack TRS 2.5mm (3-pin) + Transistor **2N2222** + Resistor `10kΩ` + Zener `3.3V` | 1 set |

---

## Pemetaan Pinout (GPIO)

### A. Unit Kontroler (ESP32-S3)
*Semua toggle switch dan tombol push button dikonfigurasi menggunakan `INPUT_PULLUP` (kaki common disatukan ke `GND`).*

| Fungsi | Komponen | Pin ESP32-S3 | Keterangan |
| :--- | :--- | :--- | :--- |
| **Pan (Kiri / Kanan)** | Toggle 1-0-1 Spring #1 | `GPIO 4`, `GPIO 5` | Kaki tengah ke GND |
| **Tilt (Atas / Bawah)** | Toggle 1-0-1 Spring #2 | `GPIO 6`, `GPIO 7` | Kaki tengah ke GND |
| **Zoom (In / Out)** | Toggle 1-0-1 Spring #3 | `GPIO 15`, `GPIO 16` | Kaki tengah ke GND |
| **PT Speed (`+` / `-`)** | Toggle 1-0-1 Spring #4 | `GPIO 17`, `GPIO 18` | Atur speed Pan/Tilt (1–10) |
| **Z Speed (`+` / `-`)** | Toggle 1-0-1 Spring #5 | `GPIO 8`, `GPIO 3` | Atur speed Zoom LANC (1–8) |
| **Wired / Wireless** | Saklar Toggle 2-Posisi | `GPIO 9` | `HIGH` = Wireless, `LOW` = Wired |
| **Pilih Kamera** | Tombol `CAM 1` s/d `CAM 4` | `GPIO 10, 11, 12, 13` | Pindah target aktif / Pairing |
| **Simpan Preset** | Tombol `SET` | `GPIO 14` | Tekan `SET` lalu `P1..P4` |
| **Panggil Preset** | Tombol `P1` s/d `P4` | `GPIO 21, 47, 48, 45` | Gerak otomatis ke posisi tersimpan |
| **Record** | Tombol `REC` | `GPIO 38` | Trigger LANC Start/Stop Rec |
| **OLED Display** | `SDA`, `SCL` | `GPIO 1`, `GPIO 2` | Komunikasi I2C |
| **RS485 Bus** | `TX`, `RX`, `DE/RE` | `GPIO 39, 40, 41` | Jalur data kabel ke Head |

### B. Unit Head Kamera (ESP32 DevKit)

| Fungsi | Komponen | Pin ESP32 | Keterangan |
| :--- | :--- | :--- | :--- |
| **Motor PAN** | TMC2209 (`STEP`, `DIR`, `EN`) | `GPIO 25, 26, 27` | `VM` ke +12V PoE, `VIO` ke 3.3V |
| **Motor TILT** | TMC2209 (`STEP`, `DIR`, `EN`) | `GPIO 32, 33, 14` | `VM` ke +12V PoE, `VIO` ke 3.3V |
| **Homing Endstop** | `PAN_HOME`, `TILT_HOME` | `GPIO 34, 35` | Wajib resistor pull-up eksternal `10kΩ` |
| **RS485 Bus** | MAX485 (`RO`, `DI`) | `GPIO 18, 19` | `DE` & `RE` ke `GND` (Mode Receive) |
| **LANC Canon** | `LANC_RX`, `LANC_TX` | `GPIO 16, 17` | Terhubung via transistor 2N2222 |

---

## Skema Rangkaian Penting

### 1. Rangkaian LANC Canon HF G70 (2.5mm TRS)
Port **REMOTE** Canon bekerja pada tegangan logika **5V Open-Collector**, sedangkan ESP32 bekerja pada **3.3V**.

```text
[JACK TRS 2.5mm KE CANON HF G70]
 ├── TIP    (Data LANC) ──┬──[ Dioda Zener 3.3V ]──► GND (Proteksi pin RX)
 │                        ├────────────────────────► Pin RX ESP32 (GPIO 16)
 │                        └───[ Collector ]
 │                                 │
 │   Pin TX ESP32 ───[ Resistor ]──┤  Transistor NPN
 │    (GPIO 17)         10k Ohm    │  (2N2222)
 │                                 │
 │                        ┌───[ Emitter ]
 │                        │
 ├── SLEEVE (Ground) ─────┴────────────────────────► GND ESP32
 └── RING   (+5V Out) ──► (Tidak digunakan / NC)
```

### 2. Isolasi Daya PoE & Daisy-Chain RS485 pada 2 Port RJ45
Untuk mencegah tegangan PoE (48V) masuk ke modul MAX485 atau bertabrakan antar-unit saat dirangkai *daisy-chain*:
- **Port RJ45 `IN` (Utama):** Terhubung ke **Active PoE Splitter** untuk mengekstrak tegangan **12V DC** bagi motor & ESP32. Jalur data pasangan pin RS485 (`Pin 1 & 2`) dipisahkan menuju modul **MAX485**.
- **Port RJ45 `OUT` (Daisy-Chain ke Head Berikutnya):** Hanya meneruskan jalur data **RS485 (`A` dan `B`)** secara paralel. Pin daya PoE (`4, 5, 7, 8`) **diputus (NC)** pada port `OUT` agar tiap Unit Head mengambil daya PoE masing-masing secara aman dari PoE Switch terdekat.
- Aktifkan saklar **Resistor Terminasi `120Ω`** (antara jalur `A` dan `B`) hanya pada **Unit Head paling ujung** dalam rantai kabel.

---

## Protokol Perintah LANC Dasar (Canon HF G70)
Komunikasi serial `9600 bps`, 8-byte per frame (siklus ~10 ms):
- **Byte 0:** `0x18` (Perintah kamera standar) / `0x28` (Perintah zoom)
- **Byte 1 (Aksi):**
  - `0x33` : Record Start / Stop
  - `0x00` s/d `0x0E` : Zoom Tele (In) — kecepatan lambat ke cepat
  - `0x10` s/d `0x1E` : Zoom Wide (Out) — kecepatan lambat ke cepat

---

## Roadmap Pengembangan
- [ ] Desain 3D Print Bracket Pan-Tilt (PETG/ABS) dengan reduksi *belt pulley* GT2 (1:5) & *bearing* sumbu.
- [ ] Firmware Controller (`ESP32-S3`): ESP-NOW Unicast, RS485 Packet Sender, Menu OLED, & Dynamic MAC Pairing (NVS).
- [ ] Firmware Unit Head (`ESP32`): `AccelStepper` non-blocking, Homing routine, LANC bit-banging/UART handler, & Flash Preset Storage.