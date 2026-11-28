# BUỔI 1 — Laptop gồm những gì & điện chạy trong máy ra sao

**Thời lượng:** khoảng 2 tiếng
**Cần chuẩn bị:** giấy bút, điện thoại để chụp ảnh. Nếu có một laptop cũ (hoặc main xác) thì tốt, không có cũng được.
**Mục tiêu cuối buổi:** bạn nói được bằng lời của mình *"cắm sạc vào thì điện đi đâu, qua những gì, để máy bật lên"*.

> Không cần nhớ công thức. Hiểu hình ảnh trước, con số sau.

---

## Phần 1 (20 phút) — Điện là gì: hình dung bằng nước

Tưởng tượng điện giống nước chảy trong ống:

| Điện | Giống với nước | Đơn vị |
|---|---|---|
| **Điện áp (U)** | Áp lực nước – nước bị đẩy mạnh hay yếu | Volt (V) |
| **Dòng điện (I)** | Lượng nước chảy qua mỗi giây | Ampe (A) |
| **Điện trở (R)** | Ống hẹp, cản nước | Ohm (Ω) |

Quy tắc duy nhất cần nhớ hôm nay: **U = I × R**
→ Áp lực giữ nguyên, ống càng hẹp (R lớn) thì nước chảy càng ít (I nhỏ).

**Áp dụng ngay vào laptop:**
- Cục sạc ghi `19V 3.42A` (hoặc `20V 3.25A`) → nó đẩy điện 19 volt, cho tối đa 3.42 ampe.
- **"Chập"** (short) = ống bị thủng thẳng xuống đất, R gần bằng 0 → dòng chạy ồ ạt → nóng, cháy, sạc tự ngắt. Đây là lỗi bạn sẽ gặp nhiều nhất khi sửa main.
- **"Mass" / GND** = mặt đất, nơi mọi dòng điện chảy về. Mọi phép đo đều đo *so với mass*.

✍️ **Bài tập 1:** Lật cục sạc laptop của bạn, ghi lại: Output bao nhiêu V, bao nhiêu A. Nhân hai số lại → được công suất (W). Ví dụ 19 × 3.42 ≈ 65W.

---

## Phần 2 (30 phút) — Mở laptop ra thấy gì

Nếu có máy cũ, tháo nắp đáy, chụp ảnh và chỉ ra từng thứ dưới đây. Nếu không có, lên Google Images gõ **"Lenovo B50-30 motherboard"** để xem.

| Bộ phận | Nó làm gì | Dễ nhận ra bằng |
|---|---|---|
| **Mainboard (bo mạch chủ)** | Tấm mạch xanh/đen lớn nhất, mọi thứ cắm vào đây | Tấm to nhất |
| **CPU** | Bộ não, tính toán | Con chip vuông lớn, thường dưới tản nhiệt |
| **RAM** | Bộ nhớ tạm khi máy chạy | Thanh dài cắm vào khe, hoặc chip hàn sẵn |
| **Ổ cứng SSD/HDD** | Lưu dữ liệu, Windows | Hộp 2.5" hoặc thanh M.2 nhỏ |
| **Pin** | Nguồn khi không cắm sạc | Khối lớn nhất, có dây cắm vào main |
| **Quạt + ống đồng** | Làm mát CPU | Ống đồng dẹt nối tới quạt |
| **Jack sạc (DC-in)** | Chỗ cắm sạc | Ở cạnh máy |
| **Pin CMOS** | Pin cúc áo, giữ giờ & cài đặt BIOS | Viên pin tròn nhỏ |
| **Card WiFi** | Kết nối mạng không dây | Thanh nhỏ có 2 dây anten đen/trắng |

✍️ **Bài tập 2:** Chụp ảnh mainboard, dùng app vẽ trên điện thoại khoanh và ghi tên ít nhất 6 bộ phận trên.

---

## Phần 3 (30 phút) — Các linh kiện nhỏ li ti trên main là gì

Trên main có hàng nghìn linh kiện tí hon. Hôm nay chỉ cần **nhận mặt** 6 loại, chưa cần hiểu sâu:

| Ký hiệu trên main | Tên | Trông như thế nào | Vai trò (hình dung bằng nước) |
|---|---|---|---|
| **R** (PR) | Điện trở | Hạt nhỏ màu đen, có số in | Đoạn ống hẹp, cản dòng |
| **C** (PC) | Tụ điện | Hạt nhỏ màu nâu/vàng, không có chữ | Bể chứa nhỏ, giữ nước ổn định, không cho áp dao động |
| **L** (PL) | Cuộn cảm | Khối vuông xám, to hơn hẳn, ghi kiểu `1R0`, `2R2` | Bánh đà, giúp dòng chảy đều |
| **D** | Diode | Hạt nhỏ có vạch ở 1 đầu | Van một chiều, nước chỉ đi 1 hướng |
| **Q** (PQ) | Transistor / MOSFET | Con chip nhỏ 3–8 chân | **Vòi nước** đóng/mở bằng tín hiệu điện |
| **U** (PU) | IC (vi mạch) | Chip có nhiều chân | Người điều khiển, ra lệnh cho các vòi |

💡 **Mẹo nhớ:** chữ **P** đứng trước (PR, PC, PL, PQ, PU) nghĩa là linh kiện thuộc **khối nguồn** (Power). Khối nguồn là chỗ hỏng nhiều nhất → sau này học kỹ nhất.

✍️ **Bài tập 3:** Zoom ảnh main của bạn (hoặc ảnh Google), tìm 1 cuộn cảm (khối vuông xám) — ngay cạnh nó gần như luôn có 1–2 con MOSFET và vài tụ. Đó là một **mạch nguồn**.

---

## Phần 4 (30 phút) — Hành trình của dòng điện khi bạn bấm nút nguồn

Đây là phần quan trọng nhất của buổi 1. Đọc chậm, vẽ lại ra giấy.

```
 ① Cục sạc 19V
      │
      ▼
 ② Jack sạc → Mạch nạp (IC nạp + MOSFET)
      │          └──► sạc vào PIN
      ▼
 ③ Nguồn chờ 3V và 5V  (luôn có điện dù máy đang TẮT)
      │
      ▼
 ④ Chip EC (KBC)  — "người gác cổng", luôn thức, chờ bạn bấm nút
      │
      │   👆 BẠN BẤM NÚT NGUỒN
      ▼
 ⑤ EC ra lệnh lần lượt bật các nguồn:
      RAM (~1.35V) → Chipset (~1.05V) → CPU (~0.6–1.2V)
      │
      ▼
 ⑥ Mỗi nguồn bật xong báo "OK" → CPU được phép chạy
      │
      ▼
 ⑦ CPU đọc BIOS → kiểm RAM → lên hình → vào Windows
```

**Ý nghĩa khi sửa máy:** máy hỏng = đứt ở một bước nào đó trong chuỗi này. Thợ giỏi chỉ đơn giản là **đo từng bước từ ① đến ⑦ để tìm chỗ đứt**.

Ví dụ:
- Cắm sạc, đèn sạc không sáng → hỏng ở ① hoặc ②.
- Đèn sạc sáng, bấm nút không gì xảy ra → nghi ③ hoặc ④.
- Quạt quay nhưng không lên hình → nghi ⑤, ⑥, ⑦ (RAM, BIOS, CPU).

✍️ **Bài tập 4:** Không nhìn tài liệu, tự vẽ lại sơ đồ 7 bước trên ra giấy. Chụp lại.

---

## Phần 5 (10 phút) — Làm quen OpenBoardView (chưa cần file)

1. Mở `D:\Phần cứng laptop\OpenBoardView\openboardview-10.0.0\openboardview.exe`
2. Bấm qua các menu cho quen mặt: **File**, **View**, **Help**.
3. Biết trước công dụng: khi có file boardview, phần mềm này cho bạn thấy **linh kiện PQ101 nằm ở đâu trên main thật**, để cầm que đo vào đúng chỗ.

(Buổi sau sẽ tải 1 bộ file miễn phí để tập dò.)

---

## ✅ Tự kiểm tra cuối buổi

Trả lời được 5 câu này là đạt:

1. Điện áp, dòng điện, điện trở — mỗi cái giống gì trong ống nước?
2. "Chập" là gì, vì sao chập thì sạc tự ngắt?
3. Chữ **P** trước ký hiệu linh kiện (PQ, PU…) nghĩa là gì?
4. Chip EC làm nhiệm vụ gì?
5. Máy cắm sạc đèn sáng, bấm nút không lên gì — nghi hỏng ở bước nào?

---

## 📺 Xem thêm (miễn phí, tuỳ chọn)
- YouTube tìm: **"điện áp dòng điện điện trở là gì"** — chọn video hoạt hình ngắn 5–10 phút.
- YouTube tìm: **"laptop motherboard explained"** — xem hình ảnh main thật.

## ➡️ Buổi 2 (dự kiến)
Đồng hồ vạn năng: cách cầm, đo điện áp, đo điện trở, **đo chập**. Bắt đầu đo thật trên main.
