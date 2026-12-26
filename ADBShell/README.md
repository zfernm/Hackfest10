# ADBShell

**Category:** Dynamic Analysis  
**Difficulty:** Medium  
**Points:** 200  
**Flag format:** `HF10{...}`

## Description

App ini terlalu paranoid — dia tahu kamu mengintip.  
Tekan tombol, dapat flag… tapi itu palsu.  
Bypass semua layer proteksi dan buktikan kamu tidak bisa dideteksi.

## Files

- `DebugTrap.apk` — Install ke device/emulator dan analisis

## Tools yang Dibutuhkan

- `jadx` / `jadx-gui` — untuk analisis statis
- `frida` + `frida-server` — untuk dynamic instrumentation
- `adb` — untuk install dan komunikasi device

## Setup

```bash
# Install APK
adb install DebugTrap.apk

# Push frida-server ke emulator (sesuaikan arsitektur: arm64 atau x86_64)
adb shell getprop ro.product.cpu.abi
adb push frida-server /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server &"

# Launch dengan Frida
frida -U -f com.ctf.debugtrap -l bypass.js
```

## Flag

```
HF10{Fr1d4_Byp4ss_4nT1_D3bug}
```
