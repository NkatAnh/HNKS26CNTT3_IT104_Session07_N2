| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
| --- | --- |
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 35 px, 35 px |
| Chiều cao tính đến viền | (Tự mở DevTools > Computed để điền số thực tế) |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

**1. Nếu bỏ quy tắc `box-sizing`, thẻ rộng bao nhiêu và vì sao?**
Thẻ sẽ rộng **367 px**. Vì mặc định trình duyệt dùng `box-sizing: content-box`, nên thuộc tính `width: 20rem` chỉ áp dụng cho vùng nội dung. Tổng chiều rộng thực tế tính đến viền sẽ cộng thêm padding và border hai bên: `320 + 20 (padding trái) + 20 (padding phải) + 6 (border trái) + 1 (border phải) = 367 px`.

**2. Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px?**
Đơn vị `rem` phụ thuộc vào cỡ chữ gốc. Ở Cỡ chữ Trung bình, `1rem = 16 px` nên `20rem = 320 px`. Khi đổi Cỡ chữ của Chrome sang Lớn, cỡ chữ gốc tăng lên `20 px` (`1rem = 20 px`), khiến `width: 20rem` trở thành `400 px`. Vì chiều rộng bị cố định bằng `width` (không dùng `max-width: 100%`), thẻ không thể co lại và rộng hơn khung 390 px của điện thoại.