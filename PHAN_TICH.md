# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bưu gửi | Chọn `"1"` (`str`) | Danh sách `<i >. <số hiệu>` từ `0` theo thứ tự tăng dần | Kho rỗng không in dòng nào, không lỗi |
| 2. Nhận bưu gửi | `text` (`str` dạng `EE` + 9 chữ số + `VN`, không phân biệt hoa thường) | `Đã nhận <SỐ HIỆU> ở vị trí <i>` (thêm vào cả `codes` và `code_set`) | Sai định dạng báo `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`; đã có báo `Lỗi: Số hiệu đã có: <SỐ HIỆU>`; hai đầu chèn đúng `0` hoặc cuối |
| 3. Phát xong bưu gửi | `text` (`str`) | `Đã phát <SỐ HIỆU>` (xóa khỏi cả `codes` và `code_set`) | Không có trong kho báo `Lỗi: Không có số hiệu: <SỐ HIỆU>`; sai định dạng báo lỗi định dạng |
| 4. Kiểm tra hàng loạt | Chuỗi nhiều số hiệu cách nhau bởi khoảng trắng hoặc dấu phẩy | `Có <k>/<n> số hiệu trong kho` và (nếu thiếu) `Không có: <danh sách>` | Chuỗi rỗng/`" , "` báo `Lỗi: Chưa nhập số hiệu nào`; chỉ cần 1 số hiệu sai định dạng là báo lỗi định dạng cả lượt |
| 5. Đo so sánh | Chọn `"5"` (`str`) | Bảng `n`, thời gian tra `list nhị phân (ms)`, `set (ms)`, bộ nhớ `list (KB)`, `set (KB)` | 60.000 lần tra trên 300.000 số hiệu xong trong `< 2 giây` |
| 6. Thoát / Khác | `"6"` hoặc chuỗi khác | `"6"` in `Kho còn <n> bưu gửi. Tạm biệt!` và thoát | Lựa chọn khác in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `tracker = Tracker(make_codes())` chứa 8 số hiệu mẫu đồng bộ trong `codes` (`list`) và `code_set` (`set`).
2. Lặp vô hạn hiển thị `show_menu()` và đọc lựa chọn `1..6`:
   - `1`: duyệt `enumerate(tracker.codes)` in từng dòng.
   - `2`: đọc số hiệu, gọi `tracker.add(text)` trong `try...except ValueError`, in vị trí nhận hoặc `Lỗi: ...`.
   - `3`: đọc số hiệu, gọi `tracker.deliver(text)` trong `try...except ValueError`, in số hiệu đã phát hoặc `Lỗi: ...`.
   - `4`: đọc chuỗi số hiệu, gọi `tracker.batch(text)` trong `try...except ValueError`, in tỉ lệ có trong kho và các số hiệu thiếu.
   - `5`: gọi `benchmark()` và in bảng số đo thời gian, bộ nhớ.
   - `6`: in số bưu gửi còn lại trong kho, lời chào tạm biệt và thoát.

## 3. has_list và deliver: giải thuật, chạy tay

### Giải thuật `has_list(self, code)`
- **B1**: Tìm vị trí chèn `pos = bisect_left(self.codes, code)`.
- **B2**: Kiểm tra `pos < len(self.codes) and self.codes[pos] == code`; trả `True` nếu đúng, `False` nếu sai (không dùng `in` trên `list`).

### Giải thuật `deliver(self, text)`
- **B1**: Chuẩn hóa và kiểm tra định dạng qua `code = check_code(text)`.
- **B2**: Tìm `pos = bisect_left(self.codes, code)`.
- **B3**: Nếu `pos >= len(self.codes) or self.codes[pos] != code`, báo `ValueError(f"Không có số hiệu: {code}")`.
- **B4**: Xóa khỏi cả hai cấu trúc: `self.codes.pop(pos)` và `self.code_set.remove(code)`, trả về `code`.

### Chạy tay trên 8 số hiệu mẫu
`codes = ["EE100200301VN", "EE100200315VN", "EE100200342VN", "EE100200388VN", "EE100200410VN", "EE100200457VN", "EE100200493VN", "EE100200520VN"]` (`len = 8`).
- **Số hiệu có trong kho (`"EE100200388VN"`)**:
  - `bisect_left` trả `pos = 3`.
  - `3 < 8` và `codes[3] == "EE100200388VN"` $\to$ `has_list` trả `True`; nếu gọi `deliver`, xóa phần tử tại vị trí `3` và xóa khỏi `code_set`.
- **Số hiệu lớn hơn mọi số hiệu (`"EE100200999VN"`)**:
  - `bisect_left` trả `pos = 8` (`== len(codes)`).
  - Kiểm tra `pos < 8` là **Sai** $\to$ không truy cập `codes[8]` (tránh `IndexError`), `has_list` trả `False`, `deliver` báo `Không có số hiệu: EE100200999VN`.

## 4. Số đo và Big-O

Phiên bản Python, máy đo: `Python 3.14.2 (AMD64)` trên Windows, `queries = 20.000`, hạt giống `20`:

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---|---|---|---|---|
| 100000 | 9.0 | 7.2 | 781 | 4096 |
| 200000 | 14.7 | 3.3 | 1562 | 8192 |
| 400000 | 17.3 | 2.8 | 3125 | 16384 |

### Bảng Big-O
| Thao tác | `list` xếp sẵn (`codes`) | `set` (`code_set`) |
|---|---|---|
| Tra cứu (`has_list` / `has_set`) | $O(\log n)$ | $O(1)$ trung bình |
| Nhận (`add`) | $O(n)$ (do `insert` dời phần tử) | $O(1)$ trung bình |
| Phát xong (`deliver`) | $O(n)$ (do `pop` dời phần tử) | $O(1)$ trung bình |
| Bộ nhớ bảng chỉ mục | $O(n)$ (~8 byte/phần tử, ít hơn ~5 lần) | $O(n)$ (bảng băm giữ hệ số tải thưa) |

## 5. Chọn list hay set

- **Khi nào nên chọn `list` xếp sẵn dù tra chậm hơn `set`**:
  - Cần **in danh sách theo thứ tự** tăng dần thường xuyên (như Chức năng 1) mà không phải gọi `sorted(code_set)` tốn $O(n \log n)$ mỗi lần.
  - Cần tìm phần tử kế tiếp / trong khoảng giá trị (dùng `bisect_left`).
  - Hệ thống hạn chế RAM (như thiết bị quét cầm tay): ở `n = 400.000`, `list` chỉ tốn `3.125 KB` so với `16.384 KB` của `set` (tiết kiệm hơn 5 lần).
- **Đề xuất cho bưu cục**:
  - Với bưu cục nhỏ/vừa (vài nghìn đến vài chục nghìn bưu gửi) và nhân viên cần xem danh sách có thứ tự: dùng `list` xếp sẵn là đủ nhanh (~15 ms cho 20.000 lần tra) và tiết kiệm bộ nhớ.
  - Với **kho tổng** xử lý hàng trăm nghìn bưu gửi và hàng chục nghìn lượt quét/phát mỗi ngày (ít khi in toàn bộ danh sách): nên chọn **`set`** (hoặc dùng `dict` nếu cần lưu thêm thông tin bưu gửi) để tra, nhận và phát xong đều đạt $O(1)$.
