# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay `find_route(routes, "TD-11")`, giới hạn 5 vòng

List tuyến ban đầu:

| Vị trí | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Mã tuyến | BT-02 | Q1-01 | Q1-07 | Q3-02 | TD-05 | TD-11 |

Đoạn dưới đây dùng mã cũ, chưa sửa. Độ dài đoạn được tính sau khi thực hiện quyết định ở mỗi vòng, theo công thức `hi - lo + 1`.

| Vòng | `lo` đầu vòng | `hi` đầu vòng | `mid` | `routes[mid]` | Quyết định | Đoạn còn lại | Độ dài sau vòng |
|---|---:|---:|---:|---|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 < TD-11 nên `lo = mid` | 2 đến 5 | 4 |
| 2 | 2 | 5 | 3 | Q3-02 | Q3-02 < TD-11 nên `lo = mid` | 3 đến 5 | 3 |
| 3 | 3 | 5 | 4 | TD-05 | TD-05 < TD-11 nên `lo = mid` | 4 đến 5 | 2 |
| 4 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11 nên `lo = mid` | 4 đến 5 | 2 |
| 5 | 4 | 5 | 4 | TD-05 | TD-05 < TD-11 nên `lo = mid` | 4 đến 5 | 2 |

Từ vòng 4, `lo = 4`, `hi = 5`, nên `mid = 4`. Sau khi chạy `lo = mid`, `lo` vẫn bằng 4. Cả `lo` và `hi` không đổi, vì vậy chương trình lặp lại mãi tại cùng một đoạn và không thể tìm đến `TD-11`.

## 2. Câu hỏi soát lỗi trả lời "không"

Câu hỏi là: **Sau mỗi vòng chưa tìm thấy, đoạn từ `lo` đến `hi` có ngắn đi ít nhất một phần tử không?**

Câu trả lời là **không, bắt đầu từ vòng 4**. Lỗi nằm ở dòng:

```python
lo = mid
```

Khi `routes[mid] < route`, vị trí `mid` đã được kiểm tra và không phải mã cần tìm. Vì vậy phải bỏ cả vị trí `mid` khỏi đoạn tìm kiếm bằng cách viết `lo = mid + 1`.

## 3. Lỗi thứ hai khi chỉ sửa dòng thứ nhất và tra `AA-00`

Giả sử chỉ sửa `lo = mid` thành `lo = mid + 1`, nhưng vẫn giữ dòng `hi = mid` như mã cũ.

`AA-00` nhỏ hơn tất cả mã trong list. Vì vậy mỗi lần so sánh đều đi vào nhánh `else` và thực hiện `hi = mid`.

| Vòng | `lo` đầu vòng | `hi` đầu vòng | `mid` | `routes[mid]` | Quyết định | Đoạn còn lại | Độ dài sau vòng |
|---|---:|---:|---:|---|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 > AA-00 nên `hi = mid` | 0 đến 2 | 3 |
| 2 | 0 | 2 | 1 | Q1-01 | Q1-01 > AA-00 nên `hi = mid` | 0 đến 1 | 2 |
| 3 | 0 | 1 | 0 | BT-02 | BT-02 > AA-00 nên `hi = mid` | 0 đến 0 | 1 |
| 4 | 0 | 0 | 0 | BT-02 | BT-02 > AA-00 nên `hi = mid` | 0 đến 0 | 1 |
| 5 | 0 | 0 | 0 | BT-02 | BT-02 > AA-00 nên `hi = mid` | 0 đến 0 | 1 |

Hàm **không dừng**. Khi đoạn chỉ còn một phần tử, `mid = lo = hi = 0`. Dòng `hi = mid` giữ `hi` bằng 0, không loại bỏ phần tử đã xét.

Lỗi thứ hai nằm ở dòng:

```python
hi = mid
```

Phải sửa thành `hi = mid - 1` để bỏ vị trí `mid` khỏi đoạn tìm kiếm.

## 4. Vì sao `Q1-07`, `BT-02` và `Q1-01` không bị treo?

Các mã này được tìm thấy trước khi chương trình rơi vào đoạn lặp không đổi `lo`, `hi`:

- `Q1-07`: nằm ngay giữa list, nên được tìm thấy ở vòng đầu tiên tại `mid = 2`.
- `BT-02`: sau hai lần thu hẹp đoạn, chương trình xét vị trí 0 và tìm thấy mã cần tìm.
- `Q1-01`: sau một lần thu hẹp đoạn, chương trình xét vị trí 1 và tìm thấy mã cần tìm.

Khi tìm thấy mã, hàm chạy `return mid` và kết thúc ngay. Vì thế hai dòng cập nhật sai chưa kịp làm chương trình lặp vô hạn trong ba trường hợp này.

## 5. Vì sao hàm sau khi sửa luôn dừng?

Sau khi sửa, hai nhánh cập nhật là:

```python
lo = mid + 1
hi = mid - 1
```

Gọi độ dài đoạn đang tìm là `hi - lo + 1`.

- Nếu `routes[mid] < route`, ta cập nhật `lo = mid + 1`. Đoạn mới bắt đầu sau `mid`, nên vị trí `mid` bị loại bỏ. Độ dài đoạn giảm ít nhất 1.
- Nếu `routes[mid] > route`, ta cập nhật `hi = mid - 1`. Đoạn mới kết thúc trước `mid`, nên vị trí `mid` bị loại bỏ. Độ dài đoạn cũng giảm ít nhất 1.

Độ dài đoạn là số nguyên không âm. Mỗi vòng chưa tìm thấy làm độ dài giảm ít nhất 1, nên không thể lặp mãi. Khi `lo > hi`, vòng lặp kết thúc và hàm trả về `None`. Nếu tìm thấy mã, hàm trả về vị trí ngay.

## 6. Số vòng nhiều nhất với 500 tuyến

Với 500 tuyến, hàm cần **nhiều nhất 9 vòng**. Mỗi vòng tìm kiếm nhị phân chia đoạn còn lại thành hai phần và chỉ giữ lại một phần. Ta có `2^9 = 512`, lớn hơn 500, nên sau nhiều nhất 9 lần chia đôi sẽ không còn phần tử để tìm.

## 7. Độ phức tạp

- **Thời gian:** `O(log n)` trong trường hợp xấu nhất, vì mỗi vòng loại bỏ khoảng một nửa số phần tử. Nếu mã cần tìm nằm ngay tại vị trí giữa thì trường hợp tốt nhất là `O(1)`.
- **Bộ nhớ phụ:** `O(1)`, vì hàm chỉ dùng một số biến (`lo`, `hi`, `mid`), không tạo thêm list và không dùng đệ quy.

## 8. Bộ dữ liệu thử

Các trường hợp dưới đây được chạy bằng hàm `find_route` sau khi sửa. Cột kết quả thật là kết quả nhận được khi chạy.

| Nhóm kiểm thử | List `routes` | Mã cần tìm | Kết quả mong đợi | Kết quả thật |
|---|---|---|---|---|
| List rỗng | `[]` | `Q1-01` | `None` | `None` |
| Một tuyến - mã nhỏ hơn | `["Q1-01"]` | `AA-00` | `None` | `None` |
| Một tuyến - mã lớn hơn | `["Q1-01"]` | `ZZ-99` | `None` | `None` |
| Hai tuyến - tìm tuyến đầu | `["Q1-01", "Q1-07"]` | `Q1-01` | `0` | `0` |
| Hai tuyến - tìm tuyến thứ hai | `["Q1-01", "Q1-07"]` | `Q1-07` | `1` | `1` |
| Tuyến đầu của list 6 tuyến | `["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` | `BT-02` | `0` | `0` |
| Tuyến cuối của list 6 tuyến | `["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` | `TD-11` | `5` | `5` |
| Mã không có trong list | `["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` | `Q2-04` | `None` | `None` |

Kết quả chạy toàn bộ chương trình `python gom_tuyen.py`:

```text
Tuyến Q1-07 -> 2
Tuyến BT-02 -> 0
Tuyến Q1-01 -> 1
Tuyến TD-11 -> 5
Tuyến Q2-04 -> None
Tuyến AA-00 -> None
```

Kết quả chạy kiểm thử `pytest -q`:

```text
....                                                                     [100%]
4 passed
```
