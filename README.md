# Merogrid

แอปดาวน์โหลดไฟล์และวิดีโอบนเดสก์ท็อป โหลดหลายส่วนพร้อมกัน โหลดต่อได้หลังปิดแอป และรับดาวน์โหลดจาก Chrome กับ Firefox

Desktop download manager for files and videos. Works with Chrome and Firefox. [English below](#english)

repo นี้มีไว้แจกตัวติดตั้งเท่านั้น ไม่มีซอร์สโค้ดของแอป

## ดาวน์โหลด

เลือกไฟล์ตามระบบของคุณจากหน้า [Releases](https://github.com/merogrid/merogrid-idm-release/releases) ตอนนี้รองรับ Linux แบบ 64 บิต (x86_64)

| ระบบ | ไฟล์ | วิธีติดตั้ง |
| :--- | :--- | :--- |
| Debian, Ubuntu | `.deb` | `sudo apt install ./Merogrid_*.deb` |
| Fedora | `.rpm` | `sudo dnf install ./Merogrid-*.rpm` |
| Arch Linux | `.pkg.tar.zst` | `sudo pacman -U merogrid-*.pkg.tar.zst` |
| Linux อื่น ๆ | `.AppImage` | `chmod +x Merogrid_*.AppImage` แล้วเปิดไฟล์ |

ถ้าใช้ AppImage ให้วางไฟล์ไว้ในที่ถาวรก่อนเปิดครั้งแรก เพราะเบราว์เซอร์จะเรียกแอปจากที่นั้น

### ตรวจไฟล์ก่อนติดตั้ง

โหลด `SHA256SUMS` มาไว้ในโฟลเดอร์เดียวกัน แล้วรัน

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## เชื่อมต่อเบราว์เซอร์

1. ในแอป ไปที่ **ตั้งค่า > เบราว์เซอร์** แล้วกดติดตั้งที่เบราว์เซอร์ที่ใช้
2. ทำตามขั้นตอนที่แอปแสดง
3. กดให้สิทธิ์ในหน้าที่ส่วนขยายเปิดขึ้นมา

เบราว์เซอร์ที่ติดตั้งแบบ Flatpak หรือ Snap เชื่อมต่อไม่ได้

## English

This repository only hosts installers. It does not contain the app's source code.

Get the file for your system from [Releases](https://github.com/merogrid/merogrid-idm-release/releases). Merogrid currently supports 64-bit Linux (x86_64).

| System | File | Install |
| :--- | :--- | :--- |
| Debian, Ubuntu | `.deb` | `sudo apt install ./Merogrid_*.deb` |
| Fedora | `.rpm` | `sudo dnf install ./Merogrid-*.rpm` |
| Arch Linux | `.pkg.tar.zst` | `sudo pacman -U merogrid-*.pkg.tar.zst` |
| Other Linux | `.AppImage` | `chmod +x Merogrid_*.AppImage`, then open it |

Keep the AppImage in a permanent folder before you open it for the first time. Browsers start the app from that location.

To check a download, put `SHA256SUMS` in the same folder and run `sha256sum -c SHA256SUMS --ignore-missing`.

To connect a browser, open **Settings > Browsers** in the app and follow the steps shown. Browsers installed with Flatpak or Snap can't connect.

## FFmpeg

This software uses [FFmpeg](https://ffmpeg.org) licensed under the LGPLv2.1 or later. Its unmodified source code is attached to each release as `ffmpeg-*.tar.xz`.
