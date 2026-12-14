# KasirWarung Android

APK ini adalah pembungkus WebView untuk aplikasi KasirWarung yang sudah ada — bukan UI native terpisah. Semua fitur (login, kasir, riwayat, shift, batal, barcode) memakai server yang sama.

## Build

```
export JAVA_HOME=/home/dana/android-tools/jdk
export ANDROID_HOME=/home/dana/android-tools/sdk
export PATH="$JAVA_HOME/bin:/home/dana/android-tools/gradle/gradle-8.7/bin:$PATH"
cd /home/dana/kasir/android && gradle assembleDebug
```

Hasil: `app/build/outputs/apk/debug/app-debug.apk`

## Server yang dipakai HP/tablet

HP harus bisa menjangkau komputer ini. Jalankan dari `/home/dana/kasir`:

```
.venv/bin/gunicorn --bind 0.0.0.0:5000 --workers 2 --threads 2 --timeout 120 app:app
```

Alamat bawaan aplikasi: `http://192.168.100.11:5000`. Kalau IP berubah, buka menu ⋮ → **Ubah server** di aplikasi.

## Pasang

```
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n id.kasir.warung/.MainActivity
```

Catatan: koneksi LAN ini HTTP biasa (tidak terenkripsi) dan APK debug signed dengan debug key. Aplikasi berhenti fungsinya kalau komputer/server mati.
