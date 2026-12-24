# Phân tích và thiết kế: lịch giao đơn Long Châu

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp lỗi / bẫy |
|---|---|---|---|
| 1. Xem đơn hai kho | Không có | In lần lượt danh sách kho A (Quận 1) và kho B (Thủ Đức), giữ nguyên thứ tự từng kho | Kho rỗng thì chỉ in tiêu đề kho, không có dòng đơn |
| 2. Thêm đơn | Kho A/B, mã đơn, giờ HH:MM | Thêm vào cuối kho tương ứng và in `Đã thêm <mã> vào kho <A/B>` | Kho sai: `Kho phải là A hoặc B`; mã sai: `Mã đơn phải có dạng LC và 4 chữ số`; mã trùng ở một trong hai kho: `Mã đơn đã có: <mã>`; giờ sai: `Giờ giao phải có dạng HH:MM từ 06:00 đến 22:00`; giờ sớm hơn đơn cuối: `Giờ giao không được sớm hơn đơn cuối của kho (<giờ>)` |
| 3. Xem lịch chung | Không có | Trộn hai kho, in danh sách tăng dần theo giờ và `Tổng <n> đơn, <c> phép so sánh` | Không sửa hai kho; nếu một kho rỗng thì kết quả là bản sao list kho còn lại và có 0 phép so sánh |
| 4. Xem k đơn sớm nhất | Chuỗi k | In k đơn đầu tiên của lịch chung, với 1 ≤ k ≤ tổng số đơn | k không phải số nguyên dương hoặc ngoài phạm vi: `Số đơn phải từ 1 đến <n>` |
| 5. Thoát | Không có | In tổng số đơn hiện có rồi kết thúc chương trình | Không có |

## 2. Luồng chương trình

1. Gọi `make_sources()` để nhận hai list đơn đã được xếp theo giờ.
2. In menu và đọc lựa chọn.
3. Nếu chọn 1, in lần lượt hai kho.
4. Nếu chọn 2, kiểm tra tên kho. Đọc mã và giờ; gọi hàm nghiệp vụ để chuẩn hóa, kiểm tra trùng, kiểm tra giờ rồi mới thêm vào cuối kho.
5. Nếu chọn 3, gọi `merge_orders()`, in lịch mới và số phép so sánh.
6. Nếu chọn 4, đọc k, kiểm tra phạm vi rồi trộn và lấy k phần tử đầu.
7. Nếu chọn 5, in tổng số đơn và thoát. Lựa chọn khác chỉ in thông báo, sau đó quay lại menu.

### Mã giả

```text
A, B = make_sources()
LẶP:
    in menu
    đọc lựa chọn
    NẾU lựa chọn = 1: in A và B
    NẾU lựa chọn = 2:
        đọc kho, mã, giờ
        thử thêm đơn hợp lệ vào cuối kho
        nếu lỗi: in "Lỗi: " + nội dung lỗi
    NẾU lựa chọn = 3:
        lịch, số_so_sánh = MERGE(A, B)
        in lịch và tổng số đơn / số so sánh
    NẾU lựa chọn = 4:
        đọc k; kiểm tra 1 <= k <= len(A) + len(B)
        in k phần tử đầu của MERGE(A, B)
    NẾU lựa chọn = 5: in tổng số đơn; DỪNG
    NẾU lựa chọn khác: in thông báo lựa chọn không hợp lệ
```

## 3. Phép trộn: giải thuật, lưu đồ, chạy tay

### Các bước của thuật toán

- B1: Tạo list kết quả rỗng `merged`; đặt hai chỉ số `i = 0`, `j = 0` và bộ đếm `comparisons = 0`.
- B2: Khi cả hai chỉ số còn nằm trong phạm vi list tương ứng, tăng bộ đếm lên 1 và so sánh giờ giao tại `store_a[i]` với `store_b[j]`.
- B3: Nếu giờ kho A nhỏ hơn hoặc bằng giờ kho B, thêm đơn A vào kết quả và tăng `i`. Ngược lại, thêm đơn B và tăng `j`.
- B4: Lặp lại B2-B3 cho đến khi một kho hết đơn.
- B5: Nối phần còn lại của kho chưa hết vào kết quả. Các phần tử này đã có thứ tự nên không cần so sánh thêm.
- B6: Trả về list kết quả mới và số phép so sánh.

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["merged = []; i = 0; j = 0; comparisons = 0"]
    B --> C{"i < len(A) và j < len(B)?"}
    C -- Không --> G["Nối phần còn lại của A và B"]
    C -- Có --> D["comparisons += 1"]
    D --> E{"A[i].giờ <= B[j].giờ?"}
    E -- Có --> F["Thêm A[i]; i += 1"]
    E -- Không --> H["Thêm B[j]; j += 1"]
    F --> C
    H --> C
    G --> I["Trả về merged, comparisons"]
    I --> J([Kết thúc])
```

### Chạy tay với dữ liệu mẫu

Kho A: 08:00 (LC1001), 09:30 (LC1003), 11:15 (LC1006).

Kho B: 07:45 (LC1002), 09:30 (LC1004), 10:00 (LC1005), 13:20 (LC1007).

| Bước | i trước | j trước | So sánh giờ | Đơn được lấy | i, j sau | Tổng so sánh |
|---:|---:|---:|---|---|---|---:|
| 1 | 0 | 0 | 08:00 và 07:45 | B: LC1002 (07:45) | 0, 1 | 1 |
| 2 | 0 | 1 | 08:00 và 09:30 | A: LC1001 (08:00) | 1, 1 | 2 |
| 3 | 1 | 1 | 09:30 và 09:30 | A: LC1003 (09:30) | 2, 1 | 3 |
| 4 | 2 | 1 | 11:15 và 09:30 | B: LC1004 (09:30) | 2, 2 | 4 |
| 5 | 2 | 2 | 11:15 và 10:00 | B: LC1005 (10:00) | 2, 3 | 5 |
| 6 | 2 | 3 | 11:15 và 13:20 | A: LC1006 (11:15) | 3, 3 | 6 |

Sau bước 6, kho A đã hết đơn. Nối phần còn lại của kho B là LC1007 (13:20), không tăng bộ đếm. Kết quả có 7 đơn và 6 phép so sánh.

## 4. Số phép so sánh và Big-O

Gọi n là số đơn kho A, m là số đơn kho B.

- Nếu n = 0 hoặc m = 0: số phép so sánh bằng 0 vì vòng lặp không chạy.
- Nếu n > 0 và m > 0, số phép so sánh ít nhất là `min(n, m)`. Trường hợp đạt mức này là toàn bộ phần tử của kho ngắn hơn đứng trước phần tử đầu tiên của kho còn lại, khiến kho ngắn hơn hết trước.
- Số phép so sánh nhiều nhất là `n + m - 1`. Mỗi lần so sánh lấy ra một phần tử; trường hợp xấu nhất chỉ dừng khi một kho vừa hết sau khi đã lấy n + m - 1 phần tử. Phần tử cuối cùng được nối đuôi mà không cần so sánh.

Độ phức tạp:

- Thời gian: `O(n + m)`, vì mỗi phần tử được đưa vào kết quả đúng một lần và mỗi vòng lặp lấy đi một phần tử.
- Bộ nhớ phụ: `O(n + m)` cho list kết quả mới. Hai list đầu vào không bị sửa đổi.

## 5. Vì sao dùng <=

Khi hai giờ bằng nhau, điều kiện `store_a[i][0] <= store_b[j][0]` là đúng nên thuật toán lấy đơn ở kho A trước. Nếu dùng `<`, khi hai giờ bằng nhau điều kiện sai, đơn kho B sẽ được lấy trước, trái với yêu cầu nghiệp vụ. Vì vậy phải dùng `<=` để bảo đảm thứ tự ưu tiên kho A khi trùng giờ.
