# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem lịch sử và điểm** | Không | Danh sách hóa đơn có STT: `1. 45.000đ`, ..., cuối cùng in `Điểm: <p> - Hạng: <hạng>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| **2. Thêm hóa đơn** | `Số tiền hóa đơn (đồng)` (str) | `Đã thêm hóa đơn <tiền>. Điểm mới: <p>.` (Hóa đơn `< 10.000đ` được `0` điểm, đúng `10.000đ` được `1` điểm) | Nhập không phải số nguyên hoặc ngoài khoảng `1.000–5.000.000`: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` |
| **3. Đếm hóa đơn lớn** | `Ngưỡng (đồng)` (str) | `Có <k> hóa đơn từ <ngưỡng> trở lên.` (bằng ngưỡng vẫn tính) | Nhập `0`, số âm, số thực, chữ hoặc bỏ trống: `Lỗi: Ngưỡng phải là số nguyên dương` |
| **4. Hóa đơn lớn nhất** | Không | `Hóa đơn lớn nhất: <tiền>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| **5. Thoát & Menu chính** | Lựa chọn `1-5` (str) | Chức năng `5` in `Cảm ơn quý khách. Hẹn gặp lại!` và thoát chương trình | Nhập ngoài `1–5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. **Khởi tạo:** Gọi `make_bills()` để lấy bản sao danh sách hóa đơn mẫu.
2. **Vòng lặp menu (`while True`):**
   * Gọi `show_menu()` hiển thị 5 lựa chọn.
   * Nhận lựa chọn từ người dùng qua `input("Chọn chức năng (1-5): ")`.
   * **Chọn 1:** Gọi `show_history(bills)` để in các hóa đơn, tính tổng điểm qua `total_points(bills)` và xếp hạng qua `tier(points)`.
   * **Chọn 2:** Nhập số tiền, gọi `add_bill(bills, amount_text)`. Nếu hợp lệ thì in số tiền vừa thêm và điểm mới; nếu sai bắt `ValueError` và in `Lỗi: <thông báo>`.
   * **Chọn 3:** Gọi `count_menu(bills)` hỏi ngưỡng, kiểm tra số nguyên dương rồi gọi `count_big(bills, threshold)` và in số lượng hóa đơn đạt ngưỡng.
   * **Chọn 4:** Gọi `largest(bills)` tìm hóa đơn lớn nhất (hoặc in `Chưa có hóa đơn nào.` nếu kết quả là `None`).
   * **Chọn 5:** In `Cảm ơn quý khách. Hẹn gặp lại!` và thoát vòng lặp (`break`).
   * **Lựa chọn khác:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| **total_points** | `bills` rỗng (`not bills`) $\rightarrow$ trả về `0` | `bills[0] // 10000 + total_points(bills[1:])` | Mỗi lần gọi cắt bỏ phần tử đầu (`bills[1:]`), độ dài danh sách giảm đúng 1 cho đến khi rỗng |
| **count_big** | `bills` rỗng (`not bills`) $\rightarrow$ trả về `0` | `(1 nếu bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Mỗi lần gọi cắt bỏ phần tử đầu (`bills[1:]`), độ dài danh sách giảm đúng 1 cho đến khi rỗng |
| **largest** | `bills` rỗng $\rightarrow$ `None`; có 1 phần tử (`len(bills) == 1`) $\rightarrow$ `bills[0]` | So sánh `bills[0]` với `largest(bills[1:])` và trả về giá trị lớn hơn | Mỗi lần gọi cắt bỏ phần tử đầu (`bills[1:]`), độ dài giảm dần 1 đơn vị về tới `len == 1` |

### Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
  = 4 + total_points([120000, 59000])
        = 12 + total_points([59000])
               = 5 + total_points([])
                     = 0
               = 5 + 0 = 5
        = 12 + 5 = 17
  = 4 + 17 = 21
```

## 4. Hội viên có 5.000 hóa đơn

* **Chuyện gì xảy ra:** Các hàm đệ quy (`total_points`, `count_big`, `largest`) sẽ sập và báo lỗi **`RecursionError: maximum recursion depth exceeded`**.
* **Vì sao:**
  * Mỗi lần gọi đệ quy giảm độ dài danh sách đi 1 phần tử nên với $5.000$ hóa đơn, chương trình cần khoảng **$5.000$–$5.001$ tầng đệ quy** xếp chồng trên *call stack*.
  * Giới hạn độ sâu đệ quy mặc định của Python (`sys.getrecursionlimit()`) chỉ là **1.000 tầng**, nên *call stack* bị tràn trước khi chạm tới trường hợp cơ sở.
  * Ngoài ra, việc tạo lát cắt `bills[1:]` ở mỗi tầng cũng tốn thêm $O(n^2)$ bộ nhớ phụ và thời gian sao chép. Với dữ liệu lớn hàng nghìn phần tử, thực tế nên chuyển sang dùng vòng lặp ($O(1)$ bộ nhớ phụ).
