
# PHÂN TÍCH VÀ THIẾT KẾ: KHUNG GIỜ CAO ĐIỂM

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text`: chuỗi `str` dạng `"HH:MM"` | Trả về giờ kiểu `int`, từ 0 đến 23. Ví dụ `"20:15"` → `20`. | Xóa khoảng trắng hai đầu. Nếu sai định dạng, giờ ngoài 0–23 hoặc phút ngoài 0–59 thì trả về `None`. |
| `count_by_hour(times)` | `times`: danh sách các chuỗi thời điểm (`list[str]`). | Trả về bộ `(counts, invalid_count)`, gồm list 24 số nguyên và số dòng lỗi. | Dòng sai định dạng hoặc ngoài phạm vi chỉ làm tăng `invalid_count`. Danh sách rỗng trả về 24 số 0 và 0 dòng lỗi. |
| `peak_hour_message(times)` | `times`: danh sách các chuỗi thời điểm (`list[str]`). | Trả về chuỗi thông báo gồm giờ cao điểm, số đơn và số dòng lỗi. | Nếu nhiều giờ bằng nhau, chọn giờ sớm hơn. Nếu không có đơn hợp lệ, trả về thông báo chưa có đơn hàng hợp lệ. Giờ một chữ số được hiển thị đủ hai chữ số. |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày chỉ có 24 khung giờ, từ 0 đến 23. Vì vậy, ta chỉ cần sử dụng một list gồm 24 phần tử, mỗi phần tử đại diện cho số đơn trong một giờ.

Khi duyệt từng dòng:
- Nếu thời gian hợp lệ, tăng ô `counts[hour]` lên 1.
- Nếu không hợp lệ, tăng biến `invalid_count` lên 1.

Sau khi duyệt hết danh sách, 24 ô đã chứa đầy đủ thông tin để tìm giờ có nhiều đơn nhất. Không cần lưu lại từng đơn hàng nên tiết kiệm bộ nhớ.

Với kịch bản chạy thử:

```python
[
    "20:15", " 09:05 ", "20:47", "13:30", "20:59",
    "24:10", "21:02", "07:60", "9:05"
]
```

Các ô có giá trị khác 0:

| Giờ | Số đơn |
|---:|---:|
| 9 | 1 |
| 13 | 1 |
| 20 | 3 |
| 21 | 1 |

Các giờ còn lại có giá trị bằng 0.

Có 3 dòng lỗi: `"24:10"`, `"07:60"`, `"9:05"`.

## 3. Các bước kiểm tra trong parse_hour

Thực hiện theo thứ tự:

1. Kiểm tra dữ liệu đầu vào có phải kiểu chuỗi `str` không.
2. Sử dụng `strip()` để xóa khoảng trắng ở hai đầu.
3. Kiểm tra độ dài chuỗi phải đúng 5 ký tự.
4. Kiểm tra ký tự ở vị trí thứ 3 (chỉ số 2) phải là dấu `:`.
5. Kiểm tra hai ký tự giờ và hai ký tự phút đều là chữ số.
6. Sử dụng `int()` chuyển phần giờ và phút thành số nguyên.
7. Kiểm tra giờ nằm trong khoảng 0–23 và phút nằm trong khoảng 0–59.
8. Nếu hợp lệ, trả về giờ; nếu không hợp lệ, trả về `None`.

**Tại sao phải kiểm tra độ dài và dấu `:` trước khi gọi `int()`?**

Vì dữ liệu có thể sai định dạng như `"9:05"`, `"ab:cd"` hoặc chuỗi rỗng. Nếu chuyển đổi trực tiếp bằng `int()`, chương trình có thể phát sinh lỗi `ValueError` và dừng chạy.

Kiểm tra cấu trúc trước giúp đảm bảo dữ liệu đúng định dạng, tránh lỗi khi chuyển đổi.

## 4. Mã giả của peak_hour_message

```text
Hàm peak_hour_message(times):

    (counts, invalid_count) = count_by_hour(times)

    total_valid = tổng các phần tử trong counts

    Nếu total_valid == 0:
        Trả về "Chưa có đơn hàng hợp lệ"
        kèm số dòng lỗi

    peak_hour = 0
    max_count = counts[0]

    Duyệt hour từ 1 đến 23:
        Nếu counts[hour] > max_count:
            max_count = counts[hour]
            peak_hour = hour

    Trả về thông báo:
        Giờ cao điểm: peak_hour:00 - peak_hour:59
        Số đơn: max_count
        Số dòng lỗi: invalid_count
```

**Cách xử lý khi hai giờ có số đơn bằng nhau:**

Sử dụng điều kiện:

```python
if counts[hour] > max_count:
```

Không sử dụng `>=`.

Vì duyệt giờ từ 0 đến 23 nên khi hai giờ có số đơn bằng nhau, giờ nhỏ hơn đã được chọn trước và không bị thay thế. Nhờ đó, hệ thống luôn chọn khung giờ sớm hơn.

## 5. Độ phức tạp

Gọi `n` là số dòng thời điểm đặt hàng.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

**Giải thích:**

- `parse_hour`: Chỉ kiểm tra một chuỗi có độ dài cố định 5 ký tự nên thời gian và bộ nhớ đều là O(1).
- `count_by_hour`: Duyệt danh sách đúng một lần, mỗi dòng chỉ cập nhật một ô đếm. List luôn có 24 phần tử nên bộ nhớ phụ là O(1).
- `peak_hour_message`: Gọi hàm đếm O(n), sau đó duyệt tối đa 24 ô để tìm giờ cao điểm. Tổng thời gian là O(n), bộ nhớ phụ O(1).

### So với cách lưu tất cả các giờ rồi sắp xếp

| Tiêu chí | Cách 24 ô đếm | Lưu tất cả rồi sắp xếp |
|---|---|---|
| Thời gian | O(n) | O(n log n) |
| Bộ nhớ phụ | O(1) | O(n) |
| Số lần duyệt | Một lần để đếm | Cần tạo list và sắp xếp |
| Hiệu quả với dữ liệu lớn | Tốt | Tốn bộ nhớ hơn |

Cách 24 ô đếm phù hợp hơn vì chỉ cần thống kê theo 24 khung giờ cố định, không cần lưu thông tin riêng của từng đơn hàng.

## 6. Thêm khung giờ vắng nhất

Để tìm khung giờ vắng nhất, có thể bổ sung một vòng lặp duyệt 24 ô đếm sau khi đã thống kê xong.

Các bước thực hiện:

1. Khởi tạo `min_count` bằng một giá trị lớn hoặc chưa có giá trị.
2. Duyệt từ giờ 0 đến giờ 23.
3. Chỉ xét những giờ có ít nhất một đơn (`counts[hour] > 0`).
4. Nếu số đơn nhỏ hơn `min_count`, cập nhật giờ vắng nhất.
5. Nếu bằng nhau, giữ nguyên giờ đang chọn để ưu tiên giờ sớm hơn.

**Độ phức tạp có thay đổi không?**

Không thay đổi.

- Thời gian: vẫn là O(n), vì chỉ duyệt thêm tối đa 24 ô.
- Bộ nhớ phụ: vẫn là O(1), vì không cần thêm list lưu từng đơn.

Như vậy, thiết kế 24 ô đếm có thể mở rộng để tìm cả giờ cao điểm và giờ vắng nhất mà vẫn đảm bảo yêu cầu hiệu suất ban đầu.
