# Trả lời S11-P1: Đoán rồi đo thẻ viewport và sáu ảnh của bảo tàng hóa thạch

## 1. Bảng dự đoán, đo thực tế và đánh giá

Ghi chú: Với `body { margin: 0; padding: 0 1rem; }` (mặc định `1rem = 16px`), vùng nội dung thực tế của `body` sẽ là:
- Ở chế độ thiết bị `390 px`: `390 - 16*2 = 358 px`.
- Ở chế độ thiết bị `1280 px`: `1280 - 16*2 = 1248 px`.

| Phần cần đoán | Dự đoán | Đo được | Đúng/Sai |
| --- | --- | --- | --- |
| Trang A, bề rộng `html` ở 390 px | 980 px (mặc định của trình duyệt di động khi không có thẻ viewport) | 980 px (có thể tới ~1216 px nếu tính phần tràn của ảnh tủ A chưa có `max-width`) | Đúng |
| Trang B, bề rộng `html` ở 390 px | 390 px (do `width=device-width`) | 390 px | Đúng |
| Trang C, bề rộng `html` ở 390 px | 640 px (do `width=640`) | 640 px | Đúng |
| Trang B, ảnh tủ A ở 390 px | 1200 x 400 (không có CSS giới hạn nên giữ nguyên kích thước thuộc tính HTML) | 1200 x 400 | Đúng |
| Trang B, ảnh tủ B ở 390 px | 358 x 400 (bị bó bề rộng `max-width: 100%` theo `body`, nhưng chiều cao vẫn giữ cứng 400 px từ HTML do thiếu `height: auto`) | 358 x 400 | Đúng |
| Trang B, ảnh tủ C ở 390 px | 358 x 119.3 (rộng bằng vùng nội dung, cao một phần ba) | 358 x 119.33 | Đúng |
| Trang B, ảnh tủ D ở 390 px | 179 x 179 (rộng 50% của 358 px = 179 px, `height: auto` giữ tỷ lệ 1:1) | 179 x 179 | Đúng |
| Trang B, ảnh tủ E ở 390 px | 320 x 320 (rộng `20rem` = `20 x 16 = 320 px`, `height: auto` giữ tỷ lệ 1:1) | 320 x 320 | Đúng |
| Trang B, ảnh tủ F ở 390 px | 400 x 400 (nghĩ ảnh giữ nguyên cỡ gốc 400 px) | 358 x 358 | Sai (xem giải thích ý 3) |
| Trang B, ảnh tủ A ở 1280 px | 1200 x 400 | 1200 x 400 | Đúng |
| Trang B, ảnh tủ B ở 1280 px | 1200 x 400 (vùng chứa 1248 px lớn hơn ảnh gốc 1200 px nên ảnh giữ nguyên cỡ) | 1200 x 400 | Đúng |
| Trang B, ảnh tủ C ở 1280 px | 1200 x 400 | 1200 x 400 | Đúng |
| Trang B, ảnh tủ D ở 1280 px | 624 x 624 (rộng 50% của 1248 px = 624 px, `height: auto` giữ tỷ lệ 1:1) | 624 x 624 | Đúng |
| Trang B, ảnh tủ E ở 1280 px | 320 x 320 (`width: 20rem = 320 px`) | 320 x 320 | Đúng |
| Trang B, ảnh tủ F ở 1280 px | 400 x 400 (giữ nguyên cỡ gốc 400 px vì nhỏ hơn vùng chứa 1248 px) | 400 x 400 | Đúng |
| Trang B có cuộn ngang ở 390 px không? | Có (vì ảnh tủ A rộng 1200 px vượt quá bề rộng 390 px của màn hình) | Có | Đúng |

## 2. Giải thích dự đoán sai / các trường hợp đặc biệt (Ý 3)

- **Trang B, ảnh tủ F ở 390 px:** Ảnh gốc có kích thước `400 x 400` px nhưng được áp dụng `max-width: 100%; height: auto;`. Vì vùng nội dung của `body` ở `390 px` chỉ rộng `358 px` (nhỏ hơn `400 px`), thuộc tính `max-width: 100%` sẽ co ảnh xuống vừa bằng `358 px` và `height: auto` tự tính lại chiều cao theo tỷ lệ `1:1` thành `358 px`. Do đó kích thước thực tế đo được là `358 x 358 px`.
- **Trang A, bề rộng `html` ở 390 px:** Do không có thẻ `<meta name="viewport">`, trình duyệt di động giả lập một khung nhìn bố cục (layout viewport) mặc định khoảng `980 px` rồi thu nhỏ cả trang lại để hiển thị vừa màn hình `390 px`.
- **Trang B có cuộn ngang ở 390 px:** Dù có thẻ viewport chuẩn, nhưng ảnh tủ A không có quy tắc CSS `max-width: 100%`, khiến ảnh rộng `1200 px` tràn ra ngoài mép phải của `body` (`390 px`) và gây ra thanh cuộn ngang.

## 3. Trả lời ý 4

### a) Vì sao ảnh tủ B méo ở 390 px còn ảnh tủ C thì không?
Cả hai thẻ `<img>` của tủ B và tủ C đều có thuộc tính HTML `width="1200" height="400"` (tỷ lệ gốc `3 : 1`).

- **Ở tủ B**, CSS chỉ viết:
  ```css
  .case-b img {
    max-width: 100%;
  }
  ```
  Khi hiển thị ở bề rộng `390 px`, `max-width: 100%` ép chiều rộng ảnh co lại theo vùng nội dung còn `358 px`, nhưng do **thiếu `height: auto;`** nên trình duyệt vẫn giữ cứng chiều cao `400 px` theo thuộc tính HTML. Tỷ lệ lúc này bị biến dạng từ `3 : 1` thành `358 : 400` khiến ảnh bị **kéo dài theo chiều dọc và méo**.

- **Ở tủ C**, CSS viết đầy đủ cả hai dòng:
  ```css
  .case-c img {
    max-width: 100%;
    height: auto;
  }
  ```
  Khi chiều rộng ảnh co xuống `358 px`, thuộc tính `height: auto;` buộc trình duyệt **tự động tính lại chiều cao theo đúng tỷ lệ gốc `3 : 1`**: `358 / 3 ≈ 119.33 px`. Nhờ giữ nguyên tỷ lệ khung hình nên ảnh tủ C **không bị méo**.

### b) Ảnh tủ D ở 1280 px rộng hơn cỡ gốc 400 px: có ổn không, sửa thế nào?
- **Có ổn không?** **Không ổn.** Ảnh tủ D có kích thước gốc là `400 x 400 px`, nhưng ở màn hình `1280 px` quy tắc `width: 50%;` ép ảnh phóng to lên thành `624 x 624 px` (lớn gấp khoảng `1.56` lần cỡ gốc). Việc phóng ảnh bitmap vượt quá độ phân giải thực tế sẽ khiến ảnh bị **mờ, vỡ hạt (pixelated)** và giảm chất lượng hiển thị.
- **Cách sửa:** Không dùng `width: 50%` (vốn luôn ép ảnh giãn ra đúng bằng 50% vùng chứa bất kể cỡ gốc). Thay vào đó, giữ đúng quy ước ảnh co giãn của môn là dùng **`max-width: 100%; height: auto;`** để ảnh không bị phóng vượt quá cỡ gốc `400 px` khi vùng chứa lớn hơn, và vẫn tự co lại trên màn hình nhỏ hơn `400 px`.
