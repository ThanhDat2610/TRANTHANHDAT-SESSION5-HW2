# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Nhập tiền gửi và lãi suất** | Tiền gửi (`str` -> `int`, từ `1.000.000` đến `10.000.000.000` đồng); Lãi suất (`str` -> `int` điểm cơ bản, từ `0` đến `20` %/năm, tối đa 2 chữ số thập phân, chấp nhận dấu `,` hoặc `.`) | `Đã lưu: gửi <tiền>, lãi <r.rr>%/năm.` | **Bẫy 4 (tiền sai):** `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`<br>**Bẫy 4 (lãi suất sai):** `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân` |
| **2. Số dư sau n tháng** | Số tháng (`str` -> `int`, từ `1` đến `600`) | `Sau <n> tháng: <số dư>` | **Chưa nhập CN1:** `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>**Bẫy 4 (tháng sai):** `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| **3. Số tháng để đạt mục tiêu** | Số tiền mục tiêu (`str` -> `int`, từ `1.000.000` đến `10.000.000.000` đồng) | `Cần <k> tháng để đạt <mục tiêu>.`<br>(**Bẫy 3 — mục tiêu ≤ tiền gửi:** `k = 0`) | **Chưa nhập CN1:** `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>**Bẫy 1 (lãi tháng = 0):** `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`<br>**Bẫy 2 (> 600 tháng):** `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`<br>**Bẫy 4 (tiền sai):** `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000` |
| **4. Bảng số dư cuối mỗi năm** | Số năm (`str` -> `int`, từ `1` đến `50`) | In từng dòng từ năm `1` đến `years`:<br>`Năm <i>: <số dư>` | **Chưa nhập CN1:** `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>**Bẫy 4 (năm sai):** `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| **5. Thoát** | Lựa chọn `"5"` | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` rồi kết thúc | Không có |
| **Chọn menu sai** | Chuỗi khác `"1"`–`"5"` | — | **Bẫy 4 (menu sai):** `Lỗi: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo trạng thái ban đầu: `principal = None`, `rate_bp = None`.
2. Lặp vô hạn cho đến khi người dùng chọn thoát:
   1. Gọi `show_menu()` để in menu chính.
   2. Đọc lựa chọn `choice` từ `input("Chọn chức năng (1-5): ").strip()`.
   3. Nếu `choice == "5"`: in lời cảm ơn và thoát vòng lặp (`break`).
   4. Nếu `choice` không thuộc `{"1", "2", "3", "4"}`: in `Lỗi: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi quay lại đầu vòng lặp.
   5. Nếu `choice` thuộc `{"2", "3", "4"}` mà `principal is None`: in `Chưa nhập tiền gửi và lãi suất (chức năng 1).` rồi quay lại đầu vòng lặp.
   6. Mở khối `try ... except ValueError as error`:
      - **Chức năng 1:** đọc và kiểm tra tiền gửi (`parse_money`), đọc và kiểm tra lãi suất (`parse_rate`). Chỉ khi cả hai hợp lệ mới gán vào `principal`, `rate_bp` và in xác nhận `Đã lưu: ...`.
      - **Chức năng 2:** đọc số tháng (`read_count` trong `[1, 600]`), gọi `balance_after(principal, rate_bp, months)` và in `Sau <months> tháng: <tiền>`.
      - **Chức năng 3:** đọc mục tiêu (`parse_money`), gọi `months_to_reach(principal, rate_bp, target)` và in `Cần <months> tháng để đạt <tiền>.`.
      - **Chức năng 4:** đọc số năm (`read_count` trong `[1, 50]`), gọi `yearly_table(principal, rate_bp, years)` và in lần lượt `Năm <i>: <tiền>`.
      - Nếu có `ValueError` phát sinh ở bất kỳ bước kiểm tra hoặc tính toán nào: in `Lỗi: {error}` rồi quay lại menu mà không dừng chương trình.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after(principal, rate_bp, months)` | `months <= 0`: trả về `principal` | Tính lãi 1 tháng `monthly_interest = principal * rate_bp // 120000`, gọi `balance_after(principal + monthly_interest, rate_bp, months - 1)` | Tham số `months` giảm đúng `1` đơn vị sau mỗi lần gọi nên chắc chắn chạm `months <= 0` sau đúng `months` bước (kể cả khi lãi bằng `0`). |
| `months_to_reach(principal, rate_bp, target, months=0)` | 1. `principal >= target`: trả về `months` (gồm cả trường hợp `0` tháng khi mục tiêu không lớn hơn tiền gửi).<br>2. `months >= MAX_MONTHS` (`600`): ném `ValueError("Cần hơn 600 tháng để đạt mục tiêu")`.<br>3. `monthly_interest <= 0`: ném `ValueError("Số dư không tăng, không bao giờ đạt mục tiêu")`. | Gọi `months_to_reach(principal + monthly_interest, rate_bp, target, months + 1)` | Ngay khi `monthly_interest == 0` (lãi suất 0% hoặc số dư quá nhỏ so với lãi suất), hàm báo lỗi và dừng **ngay ở tầng hiện tại**, không đệ quy thêm. Khi `monthly_interest >= 1`, `months` tăng `1` mỗi bước và luôn bị chặn trên bởi `MAX_MONTHS = 600` (hoặc dừng sớm hơn khi `principal >= target`). |
| `yearly_table(principal, rate_bp, years)` | `years <= 0`: trả về `[]` | Lấy danh sách các năm trước `previous_years = yearly_table(principal, rate_bp, years - 1)`, lấy số dư đầu năm hiện tại (`previous_years[-1]` nếu có, ngược lại `principal`), tính số dư cuối năm bằng `balance_after(..., rate_bp, 12)`, trả về `previous_years + [end_balance]` | Tham số `years` giảm đúng `1` mỗi lần gọi nên chắc chắn về `years <= 0`; mỗi lần gọi `balance_after(..., 12)` cũng dừng sau cố định 12 bước. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- **Số tầng gọi tối đa của `months_to_reach`:**
  Hàm bắt đầu từ `months = 0` và tăng `months` thêm `1` ở mỗi lần gọi đệ quy cho tới tối đa `months = 600` (lúc này hoặc `principal >= target` để trả về `600`, hoặc `months >= MAX_MONTHS` để ném `ValueError`). Do đó, `months_to_reach` cần tối đa **601 tầng gọi** (ứng với `months` từ `0` đến `600`).
- **Vì sao giới hạn 600 tháng giúp tránh `RecursionError`:**
  Giới hạn ngăn xếp đệ quy mặc định của Python (`sys.getrecursionlimit()`) là `1000` tầng gọi. Khi không có giới hạn `MAX_MONTHS = 600`, với mục tiêu quá lớn so với tốc độ tăng lãi (ví dụ gửi 1.000.000đ, lãi 6,5%/năm, mục tiêu 10.000.000.000đ cần hơn 1.700 tháng), hàm sẽ gọi đệ quy vượt quá `1000` tầng và làm chương trình sập với `RecursionError`. Chặn tại `MAX_MONTHS = 600` (tối đa `601` khung ngăn xếp, còn dư gần `400` tầng so với ngưỡng `1000`) đảm bảo hàm luôn kết thúc an toàn bằng `ValueError` nghiệp vụ trước khi chạm giới hạn ngăn xếp của Python. (Tương tự, chức năng 2 giới hạn tối đa `600` tháng và chức năng 4 giới hạn `50` năm với độ sâu lồng nhau tối đa `50 + 12 = 62` tầng, đều nằm rất xa ngưỡng `1000`.)
