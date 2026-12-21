# Robotik 2024: Script Latihan Robotika Raspberry Pi (Python)

Kumpulan script **Python** latihan robotika tahun 2024 untuk **Raspberry Pi**. Isinya mulai dari pengujian satu modul (LED, push button, servo, buzzer, LCD I2C, sensor ultrasonik, DHT, rotary encoder, kamera) hingga gabungan 3–4 modul dalam satu program.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-RPi.GPIO-A22846?logo=raspberrypi&logoColor=white)

## Modul yang Digunakan

| Modul | Library | Keterangan |
| --- | --- | --- |
| LED, buzzer, push button | `RPi.GPIO` | Penomoran pin **BCM**; tombol memakai pull-up internal |
| Motor servo | `RPi.GPIO` (PWM 50 Hz) | Duty cycle 2–12 untuk sudut 0°–180° |
| Sensor ultrasonik HC-SR04 | `RPi.GPIO` | Mengukur jarak dari lama pulsa ECHO |
| LCD 16x2 I2C (PCF8574) | `RPLCD` | Alamat I2C `0x27` |
| Sensor DHT11 / DHT22 | `adafruit-circuitpython-dht` (`adafruit_dht`, `board`) | Suhu & kelembapan |
| Rotary encoder | `RPi.GPIO` | Membaca CLK/DT dan tombol SW |
| Kamera Raspberry Pi | `picamera` | Preview 5 detik lalu mengambil foto |

## Struktur Proyek

```text
Code Robotik/
├── Sendiri/                    # Uji satu modul
│   ├── buttonHold.py           # Push button (tahan)
│   ├── camera.py               # PiCamera: preview & capture
│   ├── dht.py                  # Sensor DHT suhu/kelembapan
│   ├── lcdi2c.py               # LCD 16x2 I2C
│   ├── rotary.py / rotaryver2.py  # Rotary encoder (dua versi)
│   ├── servo.py                # Servo PWM
│   └── ultrasonik.py           # HC-SR04
├── Latihan/                    # Latihan gabungan
│   ├── led_button_servo.py
│   ├── led_button_ultrasonik.py
│   └── servo_buzzer_lcd.py
├── Bareng Leo/                 # Latihan bersama
│   ├── lcd_button_servo.py
│   ├── led_button_ultrasonik.py
│   └── test.py
└── Codingan/
    ├── Gabungan (3)/           # Kombinasi 3 modul
    │   ├── button_getvalue_ultrasonik_servo.py
    │   ├── button_led_buzzer.py
    │   ├── button_servo_lcd.py
    │   ├── button_ultrasonik_servo.py
    │   ├── lcd_button_servo.py
    │   ├── lcd_button_ultrasonik.py
    │   ├── lcd_dht_rotary.py / lcd_rotary_dht.py
    │   ├── lcd_dht_ultrasonik.py
    │   ├── lcd_servo_rotary.py
    │   ├── lcd_ultrasonik_servo.py
    │   ├── led_button_ultrasonik.py
    │   ├── led_ultrasonik_servo.py
    │   ├── rotary_lcd_led.py
    │   └── servo_buzzer_lcd.py
    └── Gabungan (4)/           # Kombinasi 4 modul
        └── lcd_dht_ultrasonik_button.py
```

Nama file menunjukkan modul yang dipakai, misalnya `lcd_dht_ultrasonik.py` menampilkan data DHT dan jarak ultrasonik di LCD.

## Wiring (Pin BCM yang Sering Dipakai)

Setiap script mendefinisikan pinnya sendiri di bagian atas file, jadi **cek file sebelum merangkai**. Pola yang paling sering dipakai:

| Komponen | GPIO (BCM) |
| --- | --- |
| Ultrasonik TRIG / ECHO | GPIO 4 / GPIO 17 |
| Push button | GPIO 22 (beberapa script memakai GPIO 4 atau 27) |
| Servo (sinyal PWM) | GPIO 27 (beberapa script memakai GPIO 22 atau 26) |
| Rotary encoder CLK / DT / SW | GPIO 18 / 15 / 14 (`rotaryver2.py`: 17 / 18 / 27) |
| DHT11/DHT22 (data) | GPIO 22 atau GPIO 27 (`board.D22` / `board.D27`) |
| LED | GPIO 2, 4, 13, 19, 26 (bergantung script) |
| LCD I2C SDA / SCL | GPIO 2 / GPIO 3 (pin I2C bawaan), alamat `0x27` |

> Pin ECHO HC-SR04 mengeluarkan 5V. Gunakan pembagi tegangan agar aman untuk GPIO Raspberry Pi (3.3V). Perhatikan juga bahwa GPIO 2/3 adalah jalur I2C, jadi jangan dipakai bersamaan untuk LED saat LCD terpasang.

## Prasyarat

- Raspberry Pi dengan Raspberry Pi OS
- Python 3
- I2C diaktifkan (`sudo raspi-config` → *Interface Options* → *I2C*)
- Kamera diaktifkan untuk `camera.py` (library `picamera` lama, untuk Raspberry Pi OS *Legacy*/Buster)

Instal library:

```bash
sudo apt install python3-rpi.gpio python3-picamera
pip3 install RPLCD adafruit-circuitpython-dht
```

## Menjalankan

```bash
git clone https://github.com/Alifferdiansyah334/Robotik-2024.git
cd "Robotik-2024/Code Robotik/Sendiri"
python3 ultrasonik.py
```

Script gabungan dijalankan dengan cara yang sama, misalnya:

```bash
python3 "../Codingan/Gabungan (4)/lcd_dht_ultrasonik_button.py"
```

Hentikan dengan `Ctrl+C`.

## Kontribusi

Silakan buka *issue* atau *pull request*.

## Penulis

**Muhammad Alif Ferdyansyah** ([@Alifferdiansyah334](https://github.com/Alifferdiansyah334))
