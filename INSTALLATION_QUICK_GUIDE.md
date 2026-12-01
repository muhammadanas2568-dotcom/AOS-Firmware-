AOS / ES3C28P installation quick guide

1) Ensure the firmware is for ESP32-S3 ES3C28P.
2) Use a data-capable USB-C cable and OTG adapter on Android.
3) Grant USB access to the flashing tool.
4) Enter download mode: hold BOOT, tap RESET (if available), release BOOT.
5) For a merged image made for offset 0, write it at 0x0. Verify image type and offsets first.
6) Wait for flash completion, then reboot.
7) Check display, touch rotation, Wi-Fi, SD, and audio individually.

For Arduino IDE source builds, typical starting settings:
Board ESP32S3 Dev Module; Flash Size 16MB; PSRAM OPI; USB CDC On Boot Enabled.
Exact options depend on Arduino-ESP32 core version and firmware.

Safety: ESP32 GPIO is 3.3V logic. Never assume merged BIN layout or pin mapping without confirming your board revision.
