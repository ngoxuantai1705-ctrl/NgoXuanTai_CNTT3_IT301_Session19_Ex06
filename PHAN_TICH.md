
# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

| k | Hai list đem trộn       | result sau vòng                  |
| - | ------------------------- | --------------------------------- |
| 1 | Miền Đông + Miền Tây | 05:30, 06:00, 09:15, 13:00, 22:00 |

An không được trộn vì `range(1, len(schedules) - 1)` với 3 bến chỉ chạy k = 1; cận cuối là 2 và không lấy cận cuối.

## 2. Các giá trị k theo số bến

| Số bến | k          |
| -------- | ---------- |
| 1        | Không có |
| 2        | Không có |
| 3        | 1          |
| 4        | 1, 2       |

## 3. Lỗi làm đổi lịch gốc

Với một bến, `result = schedules[0]` khiến result và lịch bến cùng trỏ một list. `board.append("21:00")` vì thế làm đổi lịch gốc. Từ hai bến, lần merge trả list mới và gán vào result, nên không còn trỏ trực tiếp vào lịch gốc.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng `result = schedules[0]` gây `IndexError` khi schedules rỗng. Khởi tạo `result = []`: xử lý được ngày không bến, không alias với lịch gốc khi chỉ một bến, và vòng lặp trộn hết các bến.

## 5. Các lần gọi merge sau khi sửa

| Lần | Gọi merge                  | Số phép so sánh |
| ---- | --------------------------- | -----------------: |
| 1    | `merge([], mien_dong)`    |                  0 |
| 2    | `merge(result, mien_tay)` |                  4 |
| 3    | `merge(result, an_suong)` |                  7 |

## 6. Số phép so sánh của trộn lần lượt

Với k bến, mỗi bến m chuyến, trường hợp nhiều nhất:
`(2m - 1) + (3m - 1) + ... + (km - 1) = m * (k * (k + 1) / 2 - 1) - (k - 1)`.

|  k |  m | Nhiều nhất |
| -: | -: | -----------: |
|  3 | 50 |          248 |
| 30 | 50 |        23171 |

## 7. So với nối rồi Merge sort

Nối tất cả list: O(km); Merge sort danh sách tổng km phần tử: O(km log(km)). Trộn lần lượt trong trường hợp này tối đa O(k²m). Nối rồi Merge sort có thể tốt hơn khi có nhiều bến vì tránh trộn lặp tăng dần kích thước kết quả.

## 8. Bộ dữ liệu thử

| Dữ liệu                                           | Kết quả mong đợi   | Kết quả sau khi sửa |
| --------------------------------------------------- | ---------------------- | ---------------------- |
| Không bến: `[]`                                 | `[]`                 | `[]`                 |
| Một bến: `[["08:00", "20:00"]]`                 | `["08:00", "20:00"]` | `["08:00", "20:00"]` |
| Hai bến: `[["06:00"], ["05:00"]]`                | `["05:00", "06:00"]` | `["05:00", "06:00"]` |
| Bến rỗng ở giữa: `[["05:00"], [], ["06:00"]]` | `["05:00", "06:00"]` | `["05:00", "06:00"]` |
