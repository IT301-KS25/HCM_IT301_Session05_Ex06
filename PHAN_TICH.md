# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi chèn: _capacity = 4, _size = 3,
_data = [Đón khách, Bến Thành, Sân bay, None], chèn vào index = 1.

Mã hiện tại: for j in range(index, size) với data[j + 1] = data[j], tức là đi từ đầu tới.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 1 | data[2] = data[1] | [Đón khách, Bến Thành, Bến Thành, None] |
| j = 2 | data[3] = data[2] | [Đón khách, Bến Thành, Bến Thành, Bến Thành] |
| sau vòng | data[1] = "Chợ Lớn" | [Đón khách, Chợ Lớn, Bến Thành, Bến Thành] |

Vòng làm mất "Sân bay": **vòng j = 1**. Lệnh data[2] = data[1] ghi đè ô 2
đang chứa "Sân bay" khi "Sân bay" chưa kịp dịch sang ô 3. Từ lúc đó "Sân bay"
không còn ở đâu trong mảng, vòng j = 2 chỉ chép lại "Bến Thành".

## 2. Vòng dịch đúng chiều; chạy tay lại

Dịch từ cuối về: for j in range(size, index, -1): data[j] = data[j - 1]

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 3 | data[3] = data[2] | [Đón khách, Bến Thành, Sân bay, Sân bay] |
| j = 2 | data[2] = data[1] | [Đón khách, Bến Thành, Bến Thành, Sân bay] |
| sau vòng | data[1] = "Chợ Lớn" | [Đón khách, Chợ Lớn, Bến Thành, Sân bay] |

Số lần dịch = 2 = n - i = 3 - 1, khớp với "dịch: 2" trong đề.
Đi từ cuối thì ô nào bị ghi đè cũng đã được chép sang ô bên phải trước đó.

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn đầu, _size = 4 và _capacity = 4, vùng lưu trữ đã đầy.
Mã hiện tại không gọi _resize nên khi dịch, ô cuối cùng cần ghi là
data[4], mà mảng chỉ có ô từ 0 đến 3, nên báo IndexError: list assignment index out of range.
Cách sửa: nếu _size == _capacity thì _resize(2 * _capacity) trước vòng dịch.

## 4. Chỉ số âm

- Mã hiện tại không có đoạn nào xử lý chỉ số âm, index âm được đưa thẳng vào range(index, size).
- index = -1: theo đặc tả phải thành -1 + size (với size = 4 là chỉ số 3, tức chèn trước điểm cuối).
  Mã hiện tại lại chạy range(-1, 4), ở j = -1 nó làm data[0] = data[-1]
  (Python hiểu data[-1] là ô cuối mảng), ghi đè mất điểm đầu, rồi vẫn tràn mảng ở j = 3.
- index = -99: theo đặc tả -99 + 4 = -95 vẫn âm nên đưa về 0 (chèn đầu).
  Mã hiện tại chạy range(-99, 4), ngay vòng đầu data[-98] = data[-99] đã báo IndexError.

## 5. Số tham chiếu phải dịch; Big-O (lộ trình 6 điểm)

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len (6) | 0 |

Công thức: n - i.

- Trường hợp xấu nhất (chèn đầu, i = 0): dịch n phần tử, **O(n)**.
- Trường hợp tốt nhất (chèn cuối, i = n): không dịch gì, **O(1)** khi vùng lưu trữ còn chỗ.
  Nếu đầy thì _resize chép n phần tử, nhưng chỉ xảy ra thưa nên chi phí trung bình mỗi lần vẫn O(1).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng: Route(), insert(0, "A") | ["A"] | ["A"], đúng |
| Chèn khi đầy: [A, B] (cap 2), insert(0, "X") | ["X", "A", "B"], cap thành 4 | ["X", "A", "B"], cap = 4, moves = 2, đúng |
| Chỉ số âm: [A, B, C], insert(-1, "X") rồi insert(-99, "Y") | ["A","B","X","C"] rồi ["Y","A","B","X","C"] | Đúng cả hai |
| Chỉ số vượt: [A, B, C], insert(99, "Z") | ["A","B","C","Z"], moves không tăng | Đúng, moves không tăng |