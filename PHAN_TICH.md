# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ → mới | Số tham chiếu phải chép |
|---|---|---|---|
| 2 | 1 | 1 → 2 | 1 |
| 3 | 2 | 2 → 4 | 2 |
| 5 | 4 | 4 → 8 | 4 |
| 9 | 8 | 8 → 16 | 8 |

Dòng đếm sai: copies += 1. Dòng này coi mỗi lần mở rộng chỉ chép 1 tham chiếu, trong khi thực tế khi mảng đầy phải chép toàn bộ size tham chiếu đang có sang vùng mới.

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Các lần mở rộng chép 1 + 2 + 4 + ... + 2^(k−1) = 2^k − 1 = n − 1 tham chiếu. Tổng chi phí n lần append nhỏ hơn 2n, nên mỗi lần append tốn O(1) khấu hao.

## 3. Chi phí của log = log + [event]

Mỗi lần tạo list mới và chép toàn bộ phần tử cũ, nên chi phí là 1 + 2 + ... + n = O(n²). Cách sửa là dùng log.append(event), chi phí O(n).

## 4. Thời gian đo được

| Số sự kiện | Thời gian (giây) |
|---|---|
| 5.000 | 0,037 |
| 10.000 | 0,151 |
| 20.000 | 0,543 |

Phiên bản Python và máy đo: Python 3.14.5, Hệ điều hành Windows 11, CPU Intel Core i5-2450M, RAM 4 GB.

## 5. sys.getsizeof đo phần nào

sys.getsizeof(log) chỉ đo bản thân list (header và mảng con trỏ), không đo các chuỗi bản ghi mà con trỏ trỏ tới.

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| simulate_append | n = 0 | (1, 0) | (1, 0) |
| simulate_append | n = 1 | (1, 0) | (1, 0) |
| simulate_append | n = 5 | (8, 7) | (8, 7) |
| simulate_append | n = 10 | (16, 15) | (16, 15) |
| simulate_append | n = 1000 | (1024, 1023) | (1024, 1023) |
| build_log | 100.000 sự kiện | đúng thứ tự, < 1 giây, không phải cùng đối tượng với đầu vào | 0,0016 s, đạt |
| log_bytes | [] | getsizeof([]) | đạt |
| log_bytes | ["GB2001 " + "x"*1000] | getsizeof(list) + getsizeof(chuỗi) | đạt |
