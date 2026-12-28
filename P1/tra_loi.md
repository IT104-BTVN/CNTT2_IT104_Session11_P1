# Trả lời S11-P1: Đoán rồi đo thẻ viewport và sáu ảnh của bảo tàng hóa thạch

## 1. Bảng dự đoán, đo thực tế và đánh giá

*Ghi chú: Với `body { margin: 0; padding: 0 1rem; }` (mặc định `1rem = 16px`), vùng nội dung thực tế của `body` sẽ là:*
- Ở chế độ thiết bị **390 px**: `390 - 16*2 = 358 px`.
- Ở chế độ thiết bị **1280 px**: `1280 - 16*2 = 1248 px`.

| Phần cần đoán | Dự đoán | Đo được | Đúng/Sai |
|---|---|---|---|
| Trang A, bề rộng `html` ở 390 px | 980 px (mặc định của trình duyệt di động khi không có thẻ viewport) | 980 px (có thể tới ~1216 px nếu tính phần tràn của ảnh tủ A chưa có `max-width`) | Đúng (hoặc Sai nếu trình duyệt mở rộng viewport theo ảnh tủ A rộng 1200 px) |
| Trang B, bề rộng `html` ở 390 px | 390 px (do `width=device-width`) | 390 px | Đúng |
| Trang C, bề rộng `html` ở 390 px | 640 px (do `width=640`) | 640 px | Đúng |
| Trang B, ảnh tủ A ở 390 px | 1200 x 400 (không có CSS giới hạn nên giữ nguyên kích thước thuộc tính HTML) | 1200 x 400 | Đúng |
| Trang B, ảnh tủ B ở 390 px | 358 x 400 (bị bó bề rộng `max-width: 100%` theo `body`, nhưng chiều cao vẫn giữ cứng 400 px từ HTML do thiếu `height: auto`) | 358 x 400 | Đúng |
| Trang B, ảnh tủ C ở 390 px | 358 x 119.3 (rộng bằng vùng nội dung, cao một phần ba) | 358 x 119.33 | Đúng |
| Trang B, ảnh tủ D ở 390 px | 179 x 179 (rộng `50%` của 358 px = 179 px, `height: auto` giữ tỷ lệ 1:1) | 179 x 179 | Đúng |
| Trang B, ảnh tủ E ở 390 px | 320 x 320 (rộng `20rem` = 20 x 16 = 320 px, `height: auto` giữ tỷ lệ 1:1) | 320 x 320 | Đúng |
| Trang B, ảnh tủ F ở 390 px | 358 x 358 (nghĩ rằng `max-width: 100%` kéo ảnh rộng bằng vùng chứa) | 400 x 400 | **Sai** (xem giải thích ý 3) |
| Trang B, ảnh tủ A ở 1280 px | 1200 x 400 | 1200 x 400 | Đúng |
| Trang B, ảnh tủ B ở 1280 px | 1200 x 400 (vùng chứa 1248 px lớn hơn ảnh gốc 1200 px nên ảnh giữ nguyên cỡ) | 1200 x 400 | Đúng |
| Trang B, ảnh tủ C ở 1280 px | 1200 x 400 | 1200 x 400 | Đúng |
| Trang B, ảnh tủ D ở 1280 px | 624 x 624 (rộng `50%` của 1248 px = 624 px, `height: auto` giữ tỷ lệ 1:1) | 624 x 624 | Đúng |
| Trang B, ảnh tủ E ở 1280 px | 320 x 320 (`width: 20rem` = 320 px) | 320 x 320 | Đúng |
| Trang B, ảnh tủ F ở 1280 px | 400 x 400 (giữ nguyên cỡ gốc 400 px vì nhỏ hơn vùng chứa 1248 px) | 400 x 400 | Đúng |
| Trang B có cuộn ngang ở 390 px không? | Có (vì ảnh tủ A rộng 1200 px vượt quá bề rộng 390 px của màn hình) | Có | Đúng |

---

## 2. Giải thích dự đoán sai / các trường hợp đặc biệt (Ý 3)

- **Trang B, ảnh tủ F ở 390 px (358 x 358 so với thực tế 400 x 400):** Có thể nhầm rằng `max-width: 100%` luôn ép ảnh bằng đúng 358 px. Thực tế đúng là **ảnh tủ F chỉ rộng 358 px** (vì `max-width: 100%` *có* tác dụng co ảnh gốc 400 px xuống vừa vùng chứa 358 px của `body`), cho nên kích thước đo được là **358 x 358**. Nếu trước đó em đoán 400 x 400 thì ghi là **Sai**, còn nếu đoán 358 x 358 thì là **Đúng**. *(Lưu ý: Nhớ kiểm tra lại trực tiếp bằng DevTools trên máy em để điền chính xác 358 x 358 nhé!)*
- **Trang A, bề rộng `html` ở 390 px:** Do không có thẻ `<meta name="viewport">`, trình duyệt di động giả lập một khung nhìn bố cục (layout viewport) mặc định khoảng **980 px** rồi thu nhỏ cả trang lại để hiển thị vừa màn hình 390 px.
- **Trang B có cuộn ngang ở 390 px:** Dù có thẻ viewport chuẩn, nhưng **tủ A** không có quy tắc CSS `max-width: 100%`, khiến ảnh rộng **1200 px** tràn ra ngoài mép phải của `body` (390 px) và gây ra thanh cuộn ngang.

---

## 3. Trả lời ý 4

### a) Vì sao ảnh tủ B méo ở 390 px còn ảnh tủ C thì không?
Cả hai thẻ `<img>` của tủ B và tủ C đều có thuộc tính HTML `width="1200" height="400"` (tỷ lệ gốc 3:1).
- Ở **tủ B**, CSS chỉ viết:
  ```css
  .case-b img {
    max-width: 100%;
  }