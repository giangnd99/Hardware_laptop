# BUỔI 1B — Bản đồ main Lenovo B50-30 (Compal LA-B102P R1.0)

> Số liệu trong bài lấy trực tiếp từ file boardview của bạn: `Mẫu boardview\Lenovo B50-30 Compal LA-B102P ... R10.bdv`
> Main này có **2.271 linh kiện, 1.073 đường điện (net)**, kích thước khoảng 22 × 23 cm, 2 mặt: **T** = mặt trên (Top), **B** = mặt dưới (Bottom). Trong OpenBoardView bấm **Space** để lật mặt.

## Nói thật trước khi học
"Hiểu toàn bộ mạch trong 1 buổi" thì thợ lâu năm cũng không làm được. Nhưng hôm nay bạn **hoàn toàn làm được** 3 việc:
1. Biết main có những **khối** nào, mỗi khối do con chip nào phụ trách.
2. Tìm được từng khối đó trên OpenBoardView.
3. Vẽ được **cây nguồn** của main: điện từ sạc đi qua chip nào để ra từng mức áp.

Làm được 3 việc này là bạn đã nắm **khung xương** của main. Các buổi sau chỉ đắp thêm chi tiết vào.

---

## 1. Main có bao nhiêu thứ (thống kê thật)

| Loại | Số lượng | Ghi chú |
|---|---|---|
| Tụ (C, PC, CA, CL…) | ~540 | Nhiều nhất. PC = tụ khối nguồn (181 con) |
| Điện trở (R, PR, RA…) | ~510 | PR = trở khối nguồn (157 con) |
| Cuộn cảm (L, PL) | ~45 | PL = cuộn nguồn (19 con) → mỗi con PL thường là đầu ra của 1 mạch nguồn |
| MOSFET / transistor (Q, PQ) | ~50 | PQ = MOSFET nguồn (23 con) |
| IC (U, PU) | ~40 | PU = IC nguồn (11 con) — **trọng tâm học** |
| Cổng cắm (J…) | ~30 | |
| Điểm đo, lỗ vít (T, H…) | còn lại | |

👉 Kết luận: **khoảng 1/4 main là khối nguồn** (các linh kiện có chữ P). Đó là lý do khối nguồn hỏng nhiều nhất và phải học đầu tiên.

---

## 2. Các con chip "chỉ huy" — tìm ngay trên OpenBoardView

Gõ tên vào ô tìm kiếm (Ctrl+F) để thấy vị trí.

### Khối xử lý chính
| Tên | Mặt | Là gì |
|---|---|---|
| **USOC1** | B | **CPU** Intel Bay Trail (Celeron N2840/N2830/Pentium N3540). CPU này gộp luôn chipset vào trong nên gọi là **SoC**. |
| **JDIMM1, JDIMM2** | B | Khe RAM DDR3L (chạy 1.35V) |
| **U56** | T | **Chip BIOS** (SPI flash 8 chân) — chứa phần mềm khởi động. Hỏng/lỗi BIOS → không lên hình |
| **U28** | T | **Chip EC/KBC** Nuvoton NPCE288 (128 chân) — "người gác cổng", quản lý nút nguồn, sạc pin, bàn phím, quạt |

### Khối nguồn (chữ P) — học kỹ nhất
| Tên | Mặt | Tạo ra nguồn gì | Ghi chú |
|---|---|---|---|
| **PU301** | B | **Mạch nạp** (IC BQ24737) | Nhận 19V từ sạc, sạc pin, tạo ra nguồn tổng **B+** |
| **PU201, PU202** | B | Bảo vệ pin, quá nhiệt | |
| **PU401** | B | **+3VALW** (3.3V luôn có) | Nguồn chờ — có điện ngay khi cắm sạc, máy chưa bật |
| **PU402** | B | **+5VALW** (5V luôn có) | Nguồn chờ |
| **PU602** | B | **+1.0VALW** | Nguồn chờ cho SoC |
| **PU601** | B | **+1.8VALW** (1.8V luôn có) | IC nhỏ 6 chân: chân 3 (LX) → cuộn PL → +1.8VALWP → qua PJ602 → **+1.8VALW**. Sau đó U59 đóng +1.8VALW thành **+1.8VS** khi máy bật |
| **PU501** | B | **+1.35V** (RAM) và **+0.675V** (VTT RAM) | Mất nguồn này → không nhận RAM |
| **PU701** | T | **+1.05VS** | |
| **PU702** | B | **+1.5VS** | Loại **LDO** (hạ áp tuyến tính, không có cuộn cảm): +5VALW vào → +1.5VSP ra |
| **PU901** | B | **VCORE** nhân CPU + nguồn **đồ hoạ (G)** trong SoC (33 chân) | 2 kênh: kênh 1 (BOOT1/UGATE1/PHASE1/LGATE1) và kênh G (…G). CPU "ra lệnh" mức áp qua SVID. Báo tốt bằng chân **VGATE** |

💡 Đọc tên nguồn:
- **ALW** = *Always* — luôn có khi cắm sạc/pin, kể cả lúc máy tắt.
- **S** (như +3VS, +1.8VS) = *System* — chỉ có khi máy **đã bật**.
- Đuôi **P** (như +3VALWP) = điện ngay tại đầu ra IC, trước khi qua cầu nối **PJ**.

### Các cầu nối nguồn (PJ) — điểm đo rất tiện
`PJ401` nối +3VALWP → +3VALW, `PJ402` nối +5VALWP → +5VALW, `PJ501/502` → +1.35V, `PJ503` → +0.675VS, `PJ602` → +1.8VALW, `PJ603` → +1.0VALW, `PJ702` → +1.05VS, `PJ704` → +1.5VS.

👉 Khi sửa, **đo áp ngay tại các PJ này** là biết nguồn nào có, nguồn nào mất. Cực kỳ nhanh.

### Công tắc nguồn "S" (bật khi máy chạy)
| Tên | Việc |
|---|---|
| **U11** | Đóng +3VALW → **+3VS**, +5VALW → **+5VS** (lệnh 3VS_ON, 5VS_ON) |
| **U59** | Đóng ra **+1.8VS**, **+1.35VS** |
| **U60** | Đóng ra **+1.0VS** |

### Các khối phụ
| Tên | Việc |
|---|---|
| **UL2** + JLAN | Mạng dây LAN (Realtek) |
| **UA2** + JSPK | Âm thanh (Realtek ALC) + loa |
| **UCR1** + JSD1 | Đầu đọc thẻ nhớ SD |
| **U58** | Hub USB (chia cổng cho webcam, Bluetooth…) |
| **U12, U13** | Công tắc nguồn 5V cho cổng USB |
| **U10** + JCRT | Cổng VGA |
| **JHDMI** + U52 | Cổng HDMI |
| **U8** + JLVDS | Cấp nguồn & tín hiệu cho **màn hình** (+LCDVDD) |
| **U17, U2407** | Cảm biến nhiệt |
| **U16** | Cảm biến gập màn hình (LID) |

### Cổng cắm (J)
`JDCIN1` jack sạc · `JBATT1` pin · `JDIMM1/2` RAM · `JHDD` ổ cứng · `JODD` ổ DVD · `JWLAN` WiFi · `JFAN` quạt · `JKB` bàn phím · `JTP` touchpad · `JPWRB` nút nguồn · `JLVDS` màn hình · `JUSB` USB · `JSPK` loa · `JLED` đèn báo.

---

## 3. Cây nguồn của main này

Đây là "khung xương" quan trọng nhất. Vẽ lại ra giấy, dán lên tường.

```
 JDCIN1 (sạc 19V)
    │
    ▼
 PU301 (IC nạp BQ24737) ──────► JBATT1 (pin)
    │
    ▼  B+ (~19V hoặc áp pin)
    │
    ├─► PU401 ──► +3VALW ─┐      (LUÔN CÓ — máy tắt vẫn có)
    ├─► PU402 ──► +5VALW ─┤
    │                     ▼
    │               U28 (EC) thức dậy, chờ nút nguồn JPWRB
    │                     │
    ├─► PU602 ──► +1.0VALW│
    ├─► PU601 ──► +1.8VALW│
    │                     │  👆 BẤM NÚT NGUỒN
    │                     ▼
    │            EC báo SoC → SoC xuất lệnh SLP_S4#, SLP_S3#
    │                     │
    ├─► PU501 ──► +1.35V (RAM) + 0.675V
    │   U11  ──► +3VS, +5VS
    │   U59  ──► +1.8VS, +1.35VS
    │   U60  ──► +1.0VS
    ├─► PU701 ──► +1.05VS
    ├─► PU702 ──► +1.5VS
    │                     │
    │                     ▼  các nguồn báo "PGOOD / PWROK"
    └─► PU901 ──► VCORE ──► USOC1 (CPU) chạy
                              │
                              ▼
                     U56 (BIOS) → RAM → màn hình → Windows
```

---

## 4. Bài thực hành trên OpenBoardView (45 phút)

1. **Tìm & chụp màn hình** từng con: `PU301`, `PU401`, `PU402`, `PU501`, `PU901`, `U28`, `USOC1`, `U56`. Nhớ ghi nó ở mặt T hay B.
2. **Theo dấu một đường điện:**
   - Tìm `PJ401`, click vào chân của nó → phần mềm hiện tên net **+3VALW** và tô sáng **mọi điểm** cùng net.
   - Bạn sẽ thấy +3VALW chạy đi khắp main, tới cả U28 (EC). Đó là lý do EC "luôn thức".
3. **Làm tương tự** với `PJ501` (+1.35V) → thấy nó chạy tới khe JDIMM1/JDIMM2.
4. **Quan sát cụm nguồn:** quanh `PU401` sẽ thấy 1 con **PL** (cuộn cảm), vài **PQ** (MOSFET) hoặc không, nhiều **PC** (tụ) và **PR** (trở). Đó là hình mẫu của *mọi* mạch nguồn — nhớ "dáng" này.

## ✅ Tự kiểm tra
1. CPU của main này tên gì trên boardview, nằm mặt nào?
2. Cắm sạc, máy chưa bật — những nguồn nào đã có điện?
3. Nguồn RAM là bao nhiêu volt, do IC nào tạo ra?
4. Chip EC tên gì? Vì sao nó phải được cấp +3VALW?
5. Muốn kiểm tra nhanh xem +5VALW có hay không, đo ở linh kiện nào?

## ➡️ Buổi 2
Cầm đồng hồ vạn năng: đo áp tại các **PJ**, đo chập các đường nguồn — áp dụng luôn trên main này.

> ⚠️ Ghi chú: Mã IC (BQ24737, NPCE288, Realtek…) suy ra từ tên net trong boardview và thông tin của main LA-B101P cùng dòng; tên thật của từng chip hãy đối chiếu trong schematic hoặc dòng chữ in trên chip.
