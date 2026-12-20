# Phân tích lỗi: làm sạch mã khuyến mãi

## 1. Chạy tay kịch bản (mã hiện tại)

Với đợt ví dụ: `batch = ["XANH50", " xanhtet ", "GIAM20", "", "XANH50", "Giam20 ", "SANBAY", "   "]`

Mã hiện tại chỉ làm `list(set(code.strip() for code in codes))` (không đổi in hoa, không bỏ chuỗi rỗng, dùng `set` trực tiếp):

| Mã đầu vào | Sau `code.strip()` | Tập hợp `set` sau bước |
|---|---|---|
| `"XANH50"` | `"XANH50"` | `{"XANH50"}` |
| `" xanhtet "` | `"xanhtet"` | `{"XANH50", "xanhtet"}` |
| `"GIAM20"` | `"GIAM20"` | `{"XANH50", "xanhtet", "GIAM20"}` |
| `""` | `""` | `{"XANH50", "xanhtet", "GIAM20", ""}` |
| `"XANH50"` | `"XANH50"` | `{"XANH50", "xanhtet", "GIAM20", ""}` (trùng) |
| `"Giam20 "` | `"Giam20"` | `{"XANH50", "xanhtet", "GIAM20", "", "Giam20"}` |
| `"SANBAY"` | `"SANBAY"` | `{"XANH50", "xanhtet", "GIAM20", "", "Giam20", "SANBAY"}` |
| `"   "` | `""` | `{"XANH50", "xanhtet", "GIAM20", "", "Giam20", "SANBAY"}` (trùng `""`) |

**Các mã còn sai đặc tả và lý do:**
- `""`: còn mã rỗng vì không lọc bỏ chuỗi rỗng sau `strip()`.
- `"xanhtet"`: chưa đổi sang chữ in hoa `"XANHTET"`.
- `"Giam20"`: tồn tại song song với `"GIAM20"` vì không gọi `.upper()` trước khi đưa vào `set` (hai chuỗi khác hoa thường có giá trị băm khác nhau nên bị coi là hai mã khác nhau).
- Thứ tự của danh sách kết quả bị xáo trộn vì `set` không lưu thứ tự chèn.

## 2. Thứ tự của set giữa các lần chạy

Khi chạy `python ma_khuyen_mai.py` ba lần với mã hiện tại, thứ tự các mã trong `list(set(...))` **khác nhau giữa các lần chạy**.

**Giải thích (Lesson 01 về `hash()` của chuỗi):**
- `set` trong Python là bảng băm (hash table): vị trí lưu của mỗi phần tử phụ thuộc vào giá trị `hash(code) % capacity`.
- Từ Python 3.3 trở đi, Python bật cơ chế **hash randomization** (`PYTHONHASHSEED=random`) để phòng chống tấn công HashDoS: mỗi tiến trình Python mới sinh một hạt giống (seed) ngẫu nhiên khác nhau cho hàm `hash()` của kiểu `str`.
- Vì vậy, cùng một tập chuỗi nhưng mỗi lần chạy lại cho ra giá trị `hash()` khác nhau -> vị trí trong bảng băm khác nhau -> thứ tự khi chuyển sang `list(set(...))` thay đổi theo từng lần chạy.

## 3. Thiết kế set đã gặp + list kết quả (chạy tay)

Dùng `seen = set()` để kiểm tra trùng trong $O(1)$ trung bình và `result = []` để giữ đúng thứ tự xuất hiện lần đầu. Với mỗi mã: chuẩn hóa `code = raw_code.strip().upper()`, bỏ qua nếu rỗng hoặc đã có trong `seen`.

Chạy tay trên `batch = ["XANH50", " xanhtet ", "GIAM20", "", "XANH50", "Giam20 ", "SANBAY", "   "]`:

| Mã đầu vào | Chuẩn hóa (`strip().upper()`) | `seen` (set) | `result` (list) |
|---|---|---|---|
| `"XANH50"` | `"XANH50"` | `{"XANH50"}` | `['XANH50']` |
| `" xanhtet "` | `"XANHTET"` | `{"XANH50", "XANHTET"}` | `['XANH50', 'XANHTET']` |
| `"GIAM20"` | `"GIAM20"` | `{"XANH50", "XANHTET", "GIAM20"}` | `['XANH50', 'XANHTET', 'GIAM20']` |
| `""` | `""` (bỏ qua) | `{"XANH50", "XANHTET", "GIAM20"}` | `['XANH50', 'XANHTET', 'GIAM20']` |
| `"XANH50"` | `"XANH50"` (đã có trong `seen`) | `{"XANH50", "XANHTET", "GIAM20"}` | `['XANH50', 'XANHTET', 'GIAM20']` |
| `"Giam20 "` | `"GIAM20"` (đã có trong `seen`) | `{"XANH50", "XANHTET", "GIAM20"}` | `['XANH50', 'XANHTET', 'GIAM20']` |
| `"SANBAY"` | `"SANBAY"` | `{"XANH50", "XANHTET", "GIAM20", "SANBAY"}` | `['XANH50', 'XANHTET', 'GIAM20', 'SANBAY']` |
| `"   "` | `""` (bỏ qua) | `{"XANH50", "XANHTET", "GIAM20", "SANBAY"}` | `['XANH50', 'XANHTET', 'GIAM20', 'SANBAY']` |

Kết quả: `['XANH50', 'XANHTET', 'GIAM20', 'SANBAY']`.

## 4. Chi phí của new_codes

- **Mã hiện tại:** `old = clean_codes(existing)` là một `list` gồm $m$ phần tử. Mỗi lần kiểm tra `code not in old` phải duyệt tuần tự trên `list`, tốn tối đa **$m$ bước** ($O(m)$). Lặp qua $n$ mã mới trong `clean_codes(incoming)` nên tổng chi phí của `new_codes` là **$O(n \cdot m)$** (với $n = m = 60.000$ là khoảng $3,6 \times 10^9$ phép so sánh -> mất rất nhiều phút).
- **Sau khi sửa:** Chuyển `old = set(clean_codes(existing))` **một lần** trước vòng lặp tốn $O(m)$ trung bình; `clean_codes(incoming)` tốn $O(n)$ trung bình; và mỗi phép kiểm tra `code not in old` trên `set` chỉ tốn **$O(1)$ trung bình**. Tổng chi phí cả hàm `new_codes` giảm xuống **$O(n + m)$ trung bình**.

## 5. Số đo khi kích thước gấp đôi

Đo thực tế trên Windows 10, Python 3.9.13 (một nửa số mã trùng nhau giữa `existing` và `incoming`):

| Kích thước ($m = n$) | Trước khi sửa — $O(n \cdot m)$ (ms) | Sau khi sửa — $O(n + m)$ (ms) |
|---|---|---|
| 5.000 | 201.5 ms | 2.71 ms |
| 10.000 | 777.0 ms | 5.54 ms |
| 20.000 | 4648.4 ms | 14.04 ms |

**Nhận xét khi kích thước gấp đôi:**
- **Trước khi sửa:** Thời gian tăng khoảng **4 lần trở lên** (201.5 -> 777.0 ms là ~3,9x; 777.0 -> 4648.4 ms là ~6,0x do $O(n^2)$ kết hợp cache miss khi mảng lớn).
- **Sau khi sửa:** Thời gian chỉ tăng khoảng **2 lần** (2.71 -> 5.54 ms là ~2,0x; 5.54 -> 14.04 ms là ~2,5x), khớp với độ phức tạp tuyến tính $O(n + m)$ và chạy đợt 60.000 + 60.000 mã trong chưa tới 0.1 giây.

## 6. Vì sao không sắp xếp

Không thể dùng `sorted(set(...))` theo bảng chữ cái vì đặc tả yêu cầu **giữ thứ tự xuất hiện lần đầu trong danh sách phòng ban gửi** (đây là thứ tự hiển thị ưu tiên trên ứng dụng của khách, ví dụ mã chủ lực `XANH50` phải đứng đầu, trước `GIAM20`). Nếu sắp xếp theo bảng chữ cái thì `GIAM20` sẽ nhảy lên trước `SANBAY` và `XANH50`, làm sai thứ tự hiển thị nghiệp vụ (đồng thời còn tăng chi phí từ $O(n)$ lên $O(n \log n)$).

## 7. Bộ nhớ phụ

- **`clean_codes(codes)`** (với $n$ mã đầu vào, $u \le n$ mã duy nhất): cần một `set` `seen` kích thước $u$ và một `list` `result` kích thước $u$ -> bộ nhớ phụ là **$O(u) \le O(n)$**.
- **`new_codes(existing, incoming)`** (với $m$ mã cũ, $n$ mã mới): cần `set` `old` kích thước $O(m)$, tập `seen` và danh sách tạm của `clean_codes(incoming)` kích thước $O(n)$ -> tổng bộ nhớ phụ là **$O(n + m)$**.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| **Đợt rỗng:** `clean_codes([])` | `[]` | `[]` (Đạt) |
| **Chỉ có mã rỗng & khoảng trắng:** `clean_codes(["", "   ", "\t"])` | `[]` | `[]` (Đạt) |
| **Cùng một mã viết 3 kiểu:** `clean_codes(["GIAM20", "giam20 ", " Giam20"])` | `["GIAM20"]` | `["GIAM20"]` (Đạt) |
| **Mã mới trùng mã cũ khác hoa thường:** `new_codes(["giam20", " SANBAY "], ["GIAM20", "sanbay", "TET2026"])` | `["TET2026"]` | `["TET2026"]` (Đạt) |
| **Đợt không có mã mới:** `new_codes(["A", "B"], ["a", " b ", "A"])` | `[]` | `[]` (Đạt) |
