# Baby Mobile Rev

**Category:** Reverse Engineering  
**Difficulty:** Easy-Medium  
**Points:** 150  
**Flag format:** `HF10{...}`

## Description

Kode mereka sudah di-obfuscate, nama method semua jadi huruf satu.  
Tapi logika tetap ada — kalau kamu cukup sabar untuk trace-nya.  
Temukan password yang tersembunyi di balik operasi bitwise.

## Files

- `XorShift.apk` — Install ke device/emulator dan analisis

## Tools yang Dibutuhkan

- `jadx` / `jadx-gui` — untuk decompile APK
- `python3` — untuk decode
- `adb` — untuk install ke device/emulator

## Setup

```bash
adb install XorShift.apk
```

## Flag

```
HF10{XorShift_0bfusc4t3d}
```
