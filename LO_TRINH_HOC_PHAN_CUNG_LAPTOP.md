# Lộ trình học phần cứng & sửa bo mạch laptop

> Phần mềm xem boardview: `OpenBoardView\openboardview-10.0.0\openboardview.exe`
> (mở file .brd, .bdv, .bv, .fz, .cad, .asc, .tvw...; kèm SumatraPDF để xem schematic song song)

---

## Giai đoạn 1 — Nền tảng điện tử (2–4 tuần)

| Chủ đề | Cần nắm |
|---|---|
| Định luật Ohm, Kirchhoff | U = I·R, chia áp, chia dòng, công suất P = U·I |
| Đồng hồ vạn năng | Đo áp, đo trở, **đo diode mode** (đo giá trị chạm đất – kỹ năng số 1 khi sửa main), đo thông mạch |
| Tụ điện | Lọc nguồn, chặn DC; tụ gốm (MLCC) hay bị chập; tụ tantalum/polymer |
| Cuộn cảm (L) | Tích trữ năng lượng trong mạch nguồn xung buck |
| Diode | Chỉnh lưu, Schottky, Zener, TVS chống sét/tĩnh điện |
| Transistor & MOSFET | **MOSFET kênh N/P** là trọng tâm: đóng ngắt nguồn, mosfet nạp, mosfet công suất |
| IC logic, cổng logic | Mức 0/1, pull-up/pull-down, open-drain |

**Tài liệu:**
- *The Art of Electronics* – Horowitz & Hill (sách gối đầu, tiếng Anh)
- Khan Academy – Electrical Engineering (miễn phí)
- All About Circuits: https://www.allaboutcircuits.com/textbook/ (sách giáo khoa online miễn phí)
- Kênh YouTube **GreatScott!**, **EEVblog** (cơ bản điện tử)
- Tiếng Việt: giáo trình "Điện tử cơ bản" (ĐH Bách Khoa / dientuvietnam.net), kênh YouTube **"Điện tử cơ bản"**, **"Hướng dẫn sửa chữa laptop – Bách Khoa"**

---

## Giai đoạn 2 — Kiến trúc laptop (2–3 tuần)

Sơ đồ khối tổng quát một mainboard laptop:

```
Adapter 19-20V ─► Mạch nạp (Charger IC: BQ24xxx, ISL95xx...) ─► VIN / Pin
                               │
            ┌──────────────────┼──────────────────────┐
            ▼                  ▼                      ▼
   Nguồn chờ 3V/5V ALW    EC/KBC (ITE, ENE, Nuvoton)   BIOS (SPI flash 25xx)
   (TPS51125, RT8205…)     điều khiển bật máy
            │                  │ (PWR_BTN → các tín hiệu EN)
            ▼                  ▼
   Nguồn RAM (VDDQ 1.2V/1.1V) → Nguồn chipset/PCH (1.0V, 1.8V)
            → Nguồn CPU VCORE (IC đa pha: ISL95xxx, NCP81xxx, RT3xxx)
            → Nguồn GPU (nếu card rời)
            ▼
   CPU ◄─► PCH ◄─► SSD (NVMe/SATA), USB, Audio, LAN/WiFi, LCD (eDP)
```

Cần học:
1. **Power sequencing** (thứ tự cấp nguồn): G3 → S5 → S3 → S0; các tín hiệu `RSMRST#`, `PWRBTN#`, `SLP_S5#`, `SLP_S4#`, `SLP_S3#`, `PWROK`, `PLTRST#`, `VR_ON`, `VR_READY`.
2. **Mạch nạp pin** và giao tiếp SMBus với pin.
3. **Nguồn xung buck** (high-side/low-side MOSFET, PWM, feedback).
4. **EC/KBC** – "bộ não" quản lý nguồn, phím, quạt.
5. **BIOS/UEFI, ME region** – lỗi BIOS gây không lên hình.
6. **USB-C PD** (máy đời mới: IC TPS65988, CYPD…).

**Tài liệu:**
- Intel **Platform Design Guide** & **datasheet PCH/CPU** (intel.com – phần Power Sequencing)
- Datasheet các IC nguồn: Texas Instruments (ti.com), Richtek, Renesas/Intersil, onsemi — đọc phần *Typical Application* và *Pin Description*
- Sách: *Laptop Repair Complete Guide* – Garry Romaneo
- Khoá **"Laptop Chip Level Repair"** (nhiều trên Udemy)

---

## Giai đoạn 3 — Đọc schematic & boardview (song song)

- **Schematic** (sơ đồ nguyên lý, PDF): cho biết linh kiện nối với nhau thế nào, tên tín hiệu.
- **Boardview** (.brd/.bdv…): cho biết linh kiện nằm **ở đâu** trên bo, net nào, giá trị đo diode tham khảo.
- Cách dùng OpenBoardView: mở file → gõ tên linh kiện (PQ101, PU501…) hoặc tên net để tìm → click chân để thấy toàn bộ điểm cùng net → lật mặt bo bằng phím **Space**.

Quy ước tên linh kiện: `PU` = IC nguồn, `PQ` = MOSFET nguồn, `PL` = cuộn nguồn, `PC` = tụ nguồn, `PR` = trở nguồn, `U` = IC, `Q` = transistor, `F` = cầu chì, `J/CN` = cổng kết nối.

**Nguồn schematic/boardview:**
- badcaps.net (forum – mục Laptop Schematics)
- laptop-schematics.com, schematic-x.blogspot.com
- Tiếng Việt: **vinafix.com** (diễn đàn sửa laptop lớn nhất VN, kho schematic + boardview), **laptopvang.com**

---

## Giai đoạn 4 — Chẩn đoán & sửa chữa thực hành

Quy trình chuẩn khi máy không lên nguồn:
1. Cắm adapter qua **đồng hồ đo dòng USB/ampe kế nguồn** → xem dòng (0A, nhảy, đứng, chập).
2. Đo trở/diode các đường nguồn chính (VIN, 3V/5V, VCORE, VDDQ) → tìm chập.
3. Chập → bơm áp tìm điểm nóng (camera nhiệt / nhựa thông / cồn).
4. Không chập → đi theo power sequence, đo từng tín hiệu EN/PG.
5. Có nguồn đủ nhưng không hình → nạp BIOS, kiểm RAM, CPU, chipset.

Kỹ năng tay nghề: hàn khò, hàn mỏ, đóng chân IC, đóng BGA (nâng cao), nạp ROM bằng **CH341A**.

**Kênh học thực chiến (rất nên xem):**
- **Northridge Fix**, **Electronics Repair School**, **Louis Rossmann** (MacBook – dạy tư duy chẩn đoán cực tốt)
- **Paul Daniels** (Laptop/MacBook board repair)
- **Laptop Repair Workshop**
- Tiếng Việt: các kênh "Sửa laptop chuyên sâu", "Học sửa main laptop" trên YouTube; nhóm Facebook **"Hội sửa chữa laptop Việt Nam"**

---

## Giai đoạn 5 — Chuyên sâu

- Card màn hình rời (NVIDIA/AMD): nguồn NVVDD, FBVDDQ, GPU detection.
- Mạch màn hình eDP, đèn nền (backlight), cảm ứng.
- Thunderbolt / USB-C retimer.
- MacBook (T2, M1/M2) – hệ thống riêng.
- Đọc hiểu protocol: SMBus/I2C, SPI, eSPI, PCIe.

---

## Bộ dụng cụ khởi đầu gợi ý
Đồng hồ vạn năng tốt (Fluke/UNI-T UT61E), nguồn DC điều chỉnh 0–30V 5A, máy khò + mỏ hàn (Quick 861DW / 2008 rẻ hơn), kính lúp hoặc kính hiển vi, nạp ROM CH341A + kẹp SOIC8, nhựa thông/flux, thiếc, bấc hút thiếc, camera nhiệt (tuỳ chọn), main hỏng để tập.

## Lời khuyên
Học bằng **main xác** + schematic + boardview của chính main đó. Mỗi lần đo, đối chiếu tên net trong schematic với vị trí trên OpenBoardView — đó là cách nhớ nhanh nhất.
