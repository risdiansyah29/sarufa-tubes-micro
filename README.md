# Reflex Master Challenge — STM32F401CC (Register-Level CMSIS)

Proyek Tugas Besar Mikrokontroler berupa gim ketangkasan refleks (**Reflex Master Challenge**) yang diimplementasikan menggunakan **STM32F401CCU6 / STM32F411CEU6 (Black Pill)** dengan metode **Register-Level Programming (CMSIS)** murni — **tanpa HAL** dan **tanpa PWM hardware**.

---

## Fitur Utama

- **Pemrograman Register-Level (CMSIS)**: Konfigurasi langsung register `RCC`, `GPIO`, `SYSCFG`, `EXTI`, `NVIC`, `TIM2`, `TIM3`, dan `USART1` pada clock internal **HSI 16 MHz**.
- **Pengukuran Reaksi Presisi Mikrodetik**: Menggunakan **EXTI1–EXTI4** (falling-edge interrupt) yang langsung mencatat timestamp dari **TIM2** (`1 µs/tick`), lalu divalidasi oleh debouncer di **TIM3** (`1 ms/tick`).
- **3 Tingkat Kesulitan Progresif**: Target jumlah LED dan batas waktu otomatis berubah setiap naik level.
- **Display 7-Segment TM1637 (Bit-Banged)**: Menampilkan sisa waktu secara *real-time* (`SS:d0`, mis. `14:00`) saat bermain serta skor akhir saat menang atau *game over*.
- **Audio Feedback Buzzer Pasif**: Nada berbeda untuk tiap LED (`C5`, `D5`, `E5`, `G5`) serta melodi khusus saat *start*, *level up*, menang, dan kalah (mendukung mode 1-pin `PB1` maupun penguat 2-pin `PB1` + `PB10`).
- **Telemetri Serial Real-Time (USART1)**: Mengirimkan status ronde, *countdown* tiap detik, waktu reaksi (`ms`), skor, dan rata-rata reaksi ke Serial Monitor pada `9600 bps 8N1`.

---

## Aturan Permainan

1. Saat dinyalakan, sistem menjalankan **Hardware Self-Test** (`8888` pada TM1637, menyalakan `LED1`–`LED4` beserta nada secara berurutan), lalu masuk ke kondisi `IDLE` (tampilan `14:00`).
2. Tekan tombol mana saja (**SW1–SW4**) untuk memulai **Level 1**.
3. LED target menyala secara acak (menggunakan PRNG *Xorshift32*, tidak mengulang LED yang sama dua kali berturut-turut). Tekan tombol yang sesuai secepat mungkin sebelum batas waktu level habis:

| Level | Target LED | Batas Waktu | Poin per Hit |
| :---: | :---: | :---: | :---: |
| **Level 1** | 7 LED | 14.0 detik | +10 |
| **Level 2** | 10 LED | 10.0 detik | +10 |
| **Level 3** | 15 LED | 7.5 detik | +10 |

4. **Menang**: Menyelesaikan seluruh target Level 1–3 (total **32 LED** / **320 poin**). Skor akhir tampil di 7-segment TM1637 dan statistik lengkap dicetak ke Serial Monitor.
5. **Game Over**: Terjadi apabila pemain **salah menekan tombol** atau **waktu level habis**. Tekan **SW1–SW4** untuk mereset permainan kembali ke `IDLE`.

---

## Pinout & Koneksi Hardware

### 1. Push Button (Input, Internal Pull-Up, Active-LOW)

| Tombol | Pin STM32 | Interrupt | Keterangan |
| :---: | :---: | :---: | :--- |
| **SW1** | `PA1` | `EXTI1` | Pasangan LED1 (Merah) |
| **SW2** | `PA2` | `EXTI2` | Pasangan LED2 (Kuning) |
| **SW3** | `PA3` | `EXTI3` | Pasangan LED3 (Hijau) |
| **SW4** | `PA4` | `EXTI4` | Pasangan LED4 (Biru) |

### 2. LED Indikator (Output Push-Pull)

| LED | Pin STM32 | Warna | Nada Benar |
| :---: | :---: | :---: | :---: |
| **LED1** | `PA5` | Merah | `NOTE_C5` (523 Hz) |
| **LED2** | `PA6` | Kuning | `NOTE_D5` (587 Hz) |
| **LED3** | `PA7` | Hijau | `NOTE_E5` (659 Hz) |
| **LED4** | `PB0` | Biru | `NOTE_G5` (784 Hz) |

### 3. Periferal Pendukung

| Periferal | Pin STM32 | Keterangan |
| :--- | :--- | :--- |
| **Buzzer Pasif** | `PB1` (opsional `PB10`) | Mode 1-pin (`PB1` & `GND`) saat `BUZZER_MODE_2PIN = 0`; mode 2-pin push-pull (`PB1` & `PB10`) saat `BUZZER_MODE_2PIN = 1` |
| **TM1637 7-Segment** | `PB8` (`CLK`), `PB9` (`DIO`) | `PB9` dilengkapi internal pull-up untuk membaca bit ACK |
| **USB-to-TTL (USART1)** | `PA9` (`TX`), `PA10` (`RX`) | AF07, `9600 bps`, `8N1` (`PA9 → RX` modul USB-TTL, `PA10 → TX` modul USB-TTL, `GND → GND`) |

> **Catatan**: Saat `BUZZER_MODE_2PIN = 0`, pin `PB10` digunakan di `EXTI1_IRQHandler` dan `TIM3_IRQHandler` sebagai indikator logika untuk pengukuran durasi ISR melalui *logic analyzer* (PulseView).

---

## Diagram Blok, Flowchart, & Skematik Rangkaian

### 1. Diagram Blok Sistem

![Diagram Blok Sistem Reflex Master](docs/images/diagram-blok.png)

### 2. Flowchart Program & State Machine

![Flowchart Program Reflex Master](docs/images/flowchart.jpg)

### 3. Skematik Rangkaian (KiCad)

![Schematic Reflex Master Challenge](docs/images/schematic.jpg)

---

## Arsitektur Firmware

- **System Clock (`RCC_Init`)**: HSI **16 MHz** (`SYSCLK = AHB = APB1 = APB2 = 16 MHz`).
- **Timer (`TIM2` & `TIM3`)**:
  - `TIM2`: Prescaler `15` (`1 MHz` / resolusi `1 µs`) untuk `delay_us()`, pembangkitan nada buzzer berbasis *software toggle*, dan pencatatan waktu reaksi (`cnt_start_us` vs `btn_capture_ts`).
  - `TIM3`: Prescaler `15`, `ARR = 999` (`1 kHz` / `1 ms` tick, prioritas NVIC `2`) untuk pewaktu level, `delay_ms()`, dan *state machine* debouncing tombol (`DEBOUNCE_PRESS_MS = 5 ms`, `DEBOUNCE_RELEASE_MS = 10 ms`).
- **External Interrupt (`EXTI1`–`EXTI4`)**: Prioritas NVIC `1`, dipicu pada *falling edge* untuk menangkap momen penekanan tombol secara akurat di level mikrodetik.
- **Game State Machine (`GameState_t`)**:
  - `STATE_IDLE` — Menunggu tombol ditekan untuk memulai Level 1.
  - `STATE_PREPARE_ROUND` — Mengacak LED target, menyalakan LED, dan memulai stopwatch reaksi (`TIM2->CNT`).
  - `STATE_WAIT_RESPONSE` — Menunggu tombol valid, memverifikasi kecocokan tombol vs LED target, menghitung skor & waktu reaksi, serta mengecek transisi naik level atau menang.
  - `STATE_INTER_ROUND` — Jeda antar ronde (`INTER_ROUND_MS = 35 ms`).
  - `STATE_GAME_OVER` — Menampilkan skor akhir dan menunggu tombol untuk reset ke `STATE_IDLE`.

---

## Contoh Output Serial Monitor (`9600 bps, 8N1`)

```text
========================================
        REFLEX MASTER READY (3 LVL)     
========================================
Level 1 :  7 LED (Acak) | Batas 14.0 dtk
Level 2 : 10 LED (Acak) | Batas 10.0 dtk
Level 3 : 15 LED (Acak) | Batas  7.5 dtk
Selesaikan semua target untuk MENANG!
Tekan SW1-SW4 untuk mulai...

[START] LEVEL 1 MULAI | Target: 7 LED | Waktu: 14.0 dtk
[WAKTU] Lvl 1 | Sisa: 13.0 dtk | Progres: 0/7 | Skor: 0
[HIT] SW2 | Lvl 1 (1/7) | Skor: 10 | Reaksi: 284 ms | Sisa: 12.7 dtk
...
>>> NAIK KE LEVEL 2! Target: 10 LED | Waktu Baru: 10.0 dtk <<<
```

---

## Struktur Proyek

```text
├── .vscode/
│   └── extensions.json   # Rekomendasi ekstensi PlatformIO IDE
├── docs/
│   └── images/
│       ├── diagram-blok.png
│       ├── flowchart.jpg
│       └── schematic.jpg
├── include/
├── lib/
├── src/
│   └── main.c            # Implementasi lengkap firmware register-level STM32
├── test/
├── .gitignore
└── platformio.ini        # Konfigurasi board blackpill_f401cc, CMSIS, ST-Link, & Serial Monitor
```

---

## Cara Build, Upload, dan Monitor

Proyek ini menggunakan **PlatformIO** dengan target board `blackpill_f401cc` dan programmer **ST-Link**.

### Konfigurasi `platformio.ini`

```ini
[env:blackpill_f401cc]
platform = ststm32
board = blackpill_f401cc
framework = cmsis
upload_protocol = stlink
monitor_speed = 9600
monitor_port = COM3
monitor_dtr = 0
monitor_rts = 0
```

> Sesuaikan `monitor_port` pada [platformio.ini](platformio.ini) jika port USB-to-TTL di komputer Anda berbeda (misalnya `COM4` atau `/dev/ttyUSB0`).

### Menggunakan VS Code (PlatformIO IDE)

1. Buka folder proyek di VS Code yang telah terpasang ekstensi **PlatformIO IDE**.
2. Klik **Build** (ikon centang) pada *bottom status bar* untuk mengompilasi `src/main.c`.
3. Hubungkan **ST-Link V2** ke board Black Pill, lalu klik **Upload** (ikon panah kanan).
4. Hubungkan modul **USB-to-TTL** ke `PA9` (`TX`), `PA10` (`RX`), dan `GND`, lalu buka **Serial Monitor** (ikon steker).

### Menggunakan PlatformIO CLI

```bash
# Build firmware
pio run

# Build dan upload via ST-Link
pio run -t upload

# Buka Serial Monitor (9600 bps)
pio device monitor
```

### Alternatif: Web Serial Monitor Console

Anda juga dapat memantau output serial, grafik waktu reaksi, dan replika hardware *real-time* langsung dari browser (Chrome / Edge berbasis Web Serial API) melalui **[Reflex Master Console](https://reflex-master-console.vercel.app)** (`9600 bps`, `8N1`, `DTR=0`, `RTS=0`).
