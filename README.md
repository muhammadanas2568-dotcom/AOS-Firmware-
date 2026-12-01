# คู่มือ AOS / ESP32-S3 ES3C28P N16R8

คู่มือภาษาไทยสำหรับติดตั้งเฟิร์มแวร์และอ้างอิงฮาร์ดแวร์ของบอร์ด 2.8-inch ESP32-S3 ES3C28P (N16R8)

> **หมายเหตุ:** รายละเอียด GPIO ด้านล่างอ้างอิงเอกสาร ES3C28P/ES3N28P ของ LCDWIKI และแหล่งข้อมูลโครงการที่สอดคล้องกัน บอร์ด/ล็อตที่แตกต่างอาจมีการเปลี่ยนแปลง ควรตรวจสอบรุ่นบนบอร์ดก่อนต่อสายภายนอก

![ภาพประกอบบอร์ด ES3C28P (ภาพวาดเพื่อประกอบคู่มือ ไม่ใช่ภาพถ่าย PCB)](images/board_overview.png)

## 1. ข้อมูลบอร์ดโดยสรุป

- MCU: ESP32-S3
- Flash: 16 MB (N16)
- PSRAM: 8 MB OPI (R8)
- จอ: IPS TFT 2.8 นิ้ว, 240 × 320 pixels, driver ILI9341V
- ระบบสัมผัส: Capacitive touch FT6336G, I²C (โดยทั่วไป address 0x38)
- Wi-Fi: 2.4 GHz 802.11 b/g/n
- Bluetooth: Bluetooth / BLE (ความสามารถของชิป; เฟิร์มแวร์อาจไม่เปิดใช้)
- ช่องเก็บข้อมูล: MicroSD ผ่าน SDIO 4-bit
- Audio: codec ES8311 และ amplifier FM8002E; มีไมโครโฟน MEMS และจุดต่อลำโพงบนรุ่นที่ติดตั้งชุดเสียง
- RGB LED: WS2812-compatible, GPIO42
- USB Type-C: จ่ายไฟและอัปโหลด
- BOOT: GPIO0
- Battery ADC: GPIO9 (วงจรแบ่งแรงดันบนบอร์ด)

![แผนผังอ้างอิง GPIO](images/pinout_reference.png)

## 2. Pin mapping

### จอ TFT ILI9341V (SPI)

| Signal | GPIO | รายละเอียด |
|---|---:|---|
| TFT_CS | 10 | Chip select, active-low |
| TFT_DC / RS | 46 | Data/Command |
| TFT_SCLK | 12 | SPI clock |
| TFT_MOSI | 11 | SPI write/data |
| TFT_MISO | 13 | SPI read |
| TFT_RST | CHIP_PU / EN | รีเซ็ตร่วมกับระบบ; โดยปกติไม่ได้ใช้ GPIO แยก |
| TFT_BL | 45 | Backlight; HIGH เปิด |

### Capacitive touch FT6336G (I²C)

| Signal | GPIO | รายละเอียด |
|---|---:|---|
| TP_SDA | 16 | I²C data |
| TP_SCL | 15 | I²C clock |
| TP_RST | 18 | Touch reset, active-low |
| TP_INT | 17 | Interrupt, active-low |

Touch controller address: โดยทั่วไป 0x38

### MicroSD (SDIO 4-bit)

| Signal | GPIO |
|---|---:|
| SD_CLK | 38 |
| SD_CMD | 40 |
| SD_D0 | 39 |
| SD_D1 | 41 |
| SD_D2 | 48 |
| SD_D3 | 47 |

### Audio / Codec (รายละเอียด pin map ที่พบในโครงการ BSP)

| Signal | GPIO | รายละเอียด |
|---|---:|---|
| AMP_EN | 1 | Enable amplifier; BSP ที่อ้างอิงระบุ active-low |
| MCLK | 4 | I²S master clock |
| BCLK | 5 | I²S bit clock |
| DOUT | 6 | I²S data ไปยัง codec/speaker |
| LRCK / WS | 7 | I²S word select |
| DIN | 8 | I²S data จาก microphone/codec |

**โปรดตรวจสอบ Audio pin map กับ revision ของบอร์ดก่อนใช้งาน:** ตาราง Audio เป็นข้อมูลจาก BSP/โครงการที่ระบุ ES3C28P ไม่ใช่ pin allocation ในหน้าสเปก LCDWIKI ทุกหน้า และอาจแตกต่างตาม revision.

### GPIO / อื่น ๆ

| Function | GPIO |
|---|---:|
| RGB LED | 42 |
| BOOT button | 0 |
| Battery ADC | 9 |
| GPIO สำหรับ expansion (ตาม BSP) | 2, 3, 14, 21 |

GPIO ที่ระบุเป็น expansion ไม่ได้หมายความว่าทุกขาจะปลอดภัย/ว่างในทุก revision; ตรวจสอบ schematic และหลีกเลี่ยงการป้อนแรงดัน 5V เข้า GPIO.

## 3. เตรียมก่อนติดตั้ง

- บอร์ด ES3C28P และสาย USB-C ที่ส่งข้อมูลได้ (ไม่ใช่สายชาร์จอย่างเดียว)
- โทรศัพท์ Android/คอมพิวเตอร์ และ USB OTG หากใช้โทรศัพท์
- ไฟล์ firmware `.bin` ที่ตรงกับรุ่นบอร์ด
- สำรองข้อมูลเดิมก่อน flash; การเขียน flash อาจลบข้อมูลเดิม
- หากใช้ไฟล์ merged BIN ให้ยืนยันว่าไฟล์ถูก merge ด้วย offsets ที่ตรงกับ partition table ของ firmware นั้น

## 4. วิธี flash firmware (merged .bin)

### Android (เครื่องมือ flash ที่รองรับ ESP32)

1. ดาวน์โหลด firmware merged BIN จากแหล่งที่เชื่อถือได้ และตรวจสอบว่าเป็น ES3C28P/ESP32-S3 ที่ตรงรุ่น.
2. เปิดเครื่องมือ flash ESP32 ที่รองรับ USB OTG และ ESP32-S3 (การรองรับเครื่องมือแต่ละแอปต่างกัน).
3. ต่อบอร์ดกับ Android ผ่าน USB OTG และอนุญาตสิทธิ USB.
4. หากบอร์ดไม่เข้าสู่โหมดดาวน์โหลด ให้กด BOOT ค้างไว้ แล้วกด/ปล่อย RESET (หรือถอดต่อ USB ตามคู่มือบอร์ด) จากนั้นปล่อย BOOT.
5. เลือกไฟล์ merged BIN และตั้ง flash address เป็น `0x0` **เฉพาะเมื่อ** ไฟล์เป็น merged image ที่สร้างให้เขียนตั้งแต่ offset 0.
6. เริ่ม flash; รอจนจบโดยไม่ถอดสาย.
7. กด RESET/ถอดต่อไฟเพื่อ reboot.

### Windows / esptool (merged BIN)

ใช้ esptool ที่ติดตั้งแล้ว:

```bash
esptool.py --chip esp32s3 --port COMx --baud 460800 write_flash --flash_mode dio --flash_size 16MB 0x0 firmware-merged.bin
```

แทน `COMx` ด้วยพอร์ตจริง; ตัวเลือก flash mode/baud อาจต้องปรับตามไฟล์และการเชื่อมต่อ. อย่าใช้คำสั่งนี้กับไฟล์ app-only ที่ไม่ได้ merge.

### กรณีไฟล์แยก 3 ส่วน

โดยทั่วไปโครงการ ESP32 Arduino อาจใช้ offsets เช่น bootloader `0x0`, partition table `0x8000`, application `0x10000` แต่ **ต้องยืนยัน offsets จากไฟล์/partition table ของ firmware รุ่นนั้นก่อน**; อย่านำ offsets นี้ไปใช้โดยเดา.

## 5. ตั้งค่าบอร์ด Arduino IDE (สำหรับ build source)

- Board: `ESP32S3 Dev Module` (หากไม่มี board package เฉพาะ ES3C28P)
- USB CDC On Boot: `Enabled` (กรณีใช้ USB native serial)
- Flash Size: `16MB`
- PSRAM: `OPI PSRAM` / `OPI` ตามตัวเลือกของ core
- USB Mode: ค่าที่รองรับ USB CDC/JTAG ตาม board package
- CPU frequency: ค่า default ของ core มักเหมาะสำหรับเริ่มต้น
- ตรวจสอบ ESP32 Arduino core version และ libraries ที่ source project ต้องการ

การเลือกค่าข้างต้นเป็นแนวทางสำหรับ build source ไม่ใช่ค่ารับรองสำหรับทุก firmware binary.

## 6. ตรวจสอบหลัง flash

- จอแสดงภาพหรือไม่; หาก backlight ติดแต่ภาพไม่ขึ้น ให้ตรวจสอบ display driver, SPI configuration และ orientation.
- Touch: ตรวจสอบว่าพิกัดตรงกับ UI และ rotation.
- Wi-Fi: ลองสแกนเครือข่าย/เชื่อมต่อ.
- MicroSD: format FAT32 และตรวจสอบว่าระบบ mount ได้.
- Audio: ทดสอบเสียงด้วยระดับเสียงต่ำก่อน.
- หากบูตวน/จอค้าง ให้ตรวจสอบ firmware ที่ตรงรุ่น, partition, PSRAM configuration และไฟเลี้ยง.

## 7. ความปลอดภัยและข้อควรระวัง

- GPIO ของ ESP32-S3 เป็น logic 3.3V; อย่าป้อน 5V เข้าขา GPIO.
- อย่าต่อ/ถอดสายหรือโมดูลขณะมีไฟ หากไม่จำเป็น.
- ตรวจสอบ pinout ของ revision ที่ถืออยู่ก่อนต่ออุปกรณ์ภายนอก.
- Flash firmware มีความเสี่ยงทำให้ข้อมูลเดิมถูกเขียนทับ.
- ไฟล์ merged BIN ต้องมี offsets และ flash layout ที่ถูกต้อง.
- ข้อมูล Audio pin map เป็นข้อมูลอ้างอิงจาก BSP; ตรวจสอบ schematic หรือทดสอบก่อนใช้งานจริง.

## 8. แหล่งอ้างอิง

- LCDWIKI ES3C28P/ES3N28P specification: https://www.lcdwiki.com/res/ES3C28P/ES3C28P_ES2N28P_Specification_V1.0.pdf
- LCDWIKI ESP-IDF demo instructions: https://www.lcdwiki.com/res/ES3C28P/2.8inch_ES3C28P_ES3N28P_ESP-IDF_Demo_Instructions.pdf
- Board Support Package pin mapping (community): https://github.com/ngttai/esp32_s3_es3c28p
- BSP implementation example: https://github.com/BruceDevices/firmware/tree/main/boards/ES3C28P

---
คู่มือเป็นเอกสารอ้างอิงทั่วไป ไม่ใช่การรับรอง firmware หรือการยืนยันว่าทุก peripheral ใช้งานได้กับทุก revision.


## ภาพขั้นตอนการติดตั้ง Firmware

![ขั้นตอนติดตั้งเฟิร์มแวร์](images/flash_steps.png)

> ภาพประกอบในชุดนี้เป็นกราฟิกที่จัดทำขึ้นเพื่อช่วยอ่านคู่มือ ไม่ใช่ภาพถ่ายบอร์ดจริงหรือ schematic จากผู้ผลิต ควรตรวจสอบ pinout กับ revision ของบอร์ดก่อนต่ออุปกรณ์ภายนอก
