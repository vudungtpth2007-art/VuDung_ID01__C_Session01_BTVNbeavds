# Phân tích và thiết kế: Quay lại, Tiến tới VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bài đang đọc | Chọn `1` (`str`) | `Đang đọc: <mã>` | Không có |
| 2. Mở bài | Chọn `2`, mã bài (`str`, chấp nhận chữ thường và khoảng trắng) | `Đang đọc: <mã>` (xóa sạch `forward`; nếu `back` đủ 5 bài thì bài cũ nhất tự rơi) | Sai dạng: `Lỗi: Mã bài phải có dạng A và 3 chữ số`<br>Trùng bài đang đọc: `Lỗi: Bạn đang đọc bài <mã>` |
| 3. Quay lại | Chọn `3` (`str`) | `Đang đọc: <mã>` (lấy bài gần nhất trong `back`) | `back` rỗng: `Lỗi: Không có bài để quay lại` |
| 4. Tiến tới | Chọn `4` (`str`) | `Đang đọc: <mã>` (lấy bài ở đỉnh `forward`) | `forward` rỗng: `Lỗi: Không có bài để tiến tới` |
| 5. Xem lịch sử | Chọn `5`, sau đó chọn `1` (quay lại) hoặc `2` (tiến tới) (`str`) | Danh sách mã bài cách nhau `, ` (bài sẽ tới trước đứng trước). Không làm đổi `back`, `forward`. | Rỗng: `(trống)`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 6. Thoát | Chọn `6` (`str`) | `Cảm ơn bạn đã đọc VnExpress!` | Không có |
| Menu chính sai | Khác `1`–`6` (`str`) | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `reader = Reader()` (`current = "A100"`, `back = deque(maxlen=5)`, `forward = []`).
2. Lặp vô hạn:
   - In menu chính và đọc lựa chọn `choice`.
   - Nếu `1`: in `Đang đọc: {reader.current}`.
   - Nếu `2`: đọc mã bài -> gọi `visit(reader, text)`:
     - Chuẩn hóa mã bằng `check_code` (sai thì báo lỗi).
     - Trùng `current` thì báo lỗi.
     - Đưa `current` vào `back`, gọi `forward.clear()`, cập nhật `current`.
   - Nếu `3`: gọi `go_back(reader)`:
     - `back` rỗng thì báo lỗi.
     - Đưa `current` vào `forward`, `current = back.pop()`.
   - Nếu `4`: gọi `go_forward(reader)`:
     - `forward` rỗng thì báo lỗi.
     - Đưa `current` vào `back`, `current = forward.pop()`.
   - Nếu `5`: hỏi loại lịch sử (`1` = `back`, `2` = `forward`) -> gọi `history(reader, which)` (đảo ngược để xem, không sửa dữ liệu). Rỗng thì in `(trống)`. Sai lựa chọn thì báo `Lựa chọn không hợp lệ.`.
   - Nếu `6`: in lời cảm ơn và dừng vòng lặp.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.
3. Mọi `ValueError` từ hàm nghiệp vụ đều được bắt và in `Lỗi: <thông báo>`, chương trình không dừng.

## 3. Trạng thái sau từng thao tác

Theo màn hình mẫu trong đề:

| Thao tác | `current` | `back` (cũ -> mới) | `forward` (đáy -> đỉnh) |
|---|---|---|---|
| Bắt đầu | `A100` | `[]` | `[]` |
| Chọn `3` (Quay lại) -> lỗi | `A100` | `[]` | `[]` |
| Chọn `2`, nhập `a201` | `A201` | `["A100"]` | `[]` |
| Chọn `2`, nhập `A202` | `A202` | `["A100", "A201"]` | `[]` |
| Chọn `2`, nhập `A202` -> lỗi | `A202` | `["A100", "A201"]` | `[]` |

## 4. `deque(maxlen)` và Big-O

- **Vì sao xóa đầu `list` (`pop(0)`) chậm và dễ sai:**
  - Chậm: khi xóa phần tử đầu, `list` phải dồn toàn bộ các phần tử còn lại sang trái một ô (`O(n)`).
  - Dễ sai: phải tự viết điều kiện kiểm tra độ dài và cắt lịch sử thủ công; nếu nhầm chỉ số (ví dụ xóa cuối thay vì xóa đầu) sẽ xóa nhầm bài vừa đọc.
- **`deque(maxlen=5)` làm gì khi `append` lúc đã đủ 5 phần tử:**
  - Tự động đẩy phần tử **cũ nhất ở đầu trái** ra và thêm phần tử mới vào **cuối phải** trong một thao tác `O(1)`. Bài vừa đọc luôn nằm ở cuối và được giữ lại.
- **Độ phức tạp Big-O:**

| Thao tác | Độ phức tạp | Giải thích ngắn |
|---|---|---|
| `visit` | `O(1)` (hoặc `O(k)` với `k = len(forward)` khi `clear()`) | Kiểm tra mã, `append` vào `deque`, xóa `forward` |
| `go_back` | `O(1)` | `append` vào `forward` và `pop()` cuối `deque` |
| `go_forward` | `O(1)` | `append` vào `deque` và `pop()` cuối `list` |
| `history` | `O(n)` | Sao chép và đảo ngược để hiển thị (với `back` tối đa 5 nên rất nhỏ) |
| Xóa đầu `list` cũ (`pop(0)`) | `O(n)` | Phải dịch toàn bộ phần tử còn lại sang trái |
