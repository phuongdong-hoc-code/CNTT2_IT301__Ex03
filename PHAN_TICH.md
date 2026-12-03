# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay `reverse_code("ABC")`

| Lời gọi | Gọi tiếp | Giá trị trả về |
| --- | --- | --- |
| `reverse_code("ABC")` | `"A" + reverse_code("BC")` | `"A" + "CB" = "ACB"` *(với mã cũ là `"A" + "BC" = "ABC"`)* |
| `reverse_code("BC")` | `"B" + reverse_code("C")` | `"B" + "C" = "BC"` |
| `reverse_code("C")` | `"C" + reverse_code("")` | `"C" + "" = "C"` |
| `reverse_code("")` | *(Cơ sở `code == ""`)* | `""` |

* **Vì sao kết quả không đổi:** Phần ghép đặt `code[0]` ở **phía trước** kết quả đảo của `code[1:]` (`code[0] + reverse_code(code[1:])`), giữ nguyên thứ tự gốc thay vì đưa ký tự đầu xuống cuối.

* **Cách sửa phần ghép:** Đưa `code[0]` ra phía sau lời gọi đệ quy trên `code[1:]`:

  ```python
  return reverse_code(code[1:]) + code[0]
  ```

## 2. Chạy tay `is_symmetric("7887")`

| Lời gọi | Chuỗi | Ghi chú |
| --- | --- | --- |
| 1 | `"7887"` | `len == 4 != 1`; `'7' == '7'`, gọi tiếp `is_symmetric("88")` |
| 2 | `"88"` | `len == 2 != 1`; `'8' == '8'`, gọi tiếp `is_symmetric("")` |
| 3 | `""` | `len == 0 != 1`; chạy tới `if code[0] != code[-1]:` -> gây `IndexError: string index out of range` |

* **Lời gọi gây `IndexError` và lý do:** Lời gọi thứ 3 với chuỗi rỗng `""` gây lỗi vì cơ sở chỉ kiểm tra `len(code) == 1` nên bỏ qua `len(code) == 0`. Khi chuỗi rỗng đi qua bước kiểm tra độ dài, câu lệnh `code[0]` truy cập chỉ số `0` trên chuỗi rỗng và báo `IndexError`.

## 3. Vì sao `"121"` vẫn đúng; mã độ dài lẻ thử thêm

* **Vì sao `"121"` vẫn đúng:** Chuỗi `"121"` có độ dài lẻ ($3$). Bước 1 so `'1' == '1'` và gọi `is_symmetric("2")`. Bước 2 gặp chuỗi độ dài $1$ (`"2"`) nên chạm đúng cơ sở `len(code) == 1` và trả về `True` mà không đi tới chuỗi rỗng.
* **Thử thêm mã độ dài lẻ không đối xứng:** Ví dụ `"123"`. Bước 1 so `'1' != '3'` nên trả về `False` ngay từ đầu; hoặc `"1213"` (độ dài chẵn không đối xứng) -> `"213"` -> `'2' != '3'` -> `False`. Với chuỗi lẻ không đối xứng như `"123"`, kết quả vẫn là `False`.

## 4. Cơ sở mới; kiểm tra với `""`, `"11"`, `"12"`

* **Cơ sở mới:** Bao phủ cả chuỗi rỗng và chuỗi độ dài $1$ (`len(code) <= 1`):

  ```python
  if len(code) <= 1:
      return True
  ```

* **Kiểm tra:**

  * `is_symmetric("")`: `len("") == 0 <= 1` -> trả về `True`.
  * `is_symmetric("11")`: `len("11") == 2`, `'1' == '1'` -> gọi `is_symmetric("")` -> `len("") == 0 <= 1` -> trả về `True`.
  * `is_symmetric("12")`: `len("12") == 2`, `'1' != '2'` -> trả về `False`.

## 5. Ba câu hỏi kiểm tra sau khi sửa

* **`reverse_code(code)`:**

  * **Cơ sở:** Đúng (`code == ""` trả về `""`, chuỗi 1 ký tự trả về chính nó).
  * **Phần ghép:** Đúng (`reverse_code(code[1:]) + code[0]` đảo phần sau rồi ghép ký tự đầu vào cuối).
  * **Tiến về cơ sở:** Đúng (mỗi bước cắt `code[1:]` giảm 1 ký tự, luôn tiến về `""`).

* **`is_symmetric(code)`:**

  * **Cơ sở:** Đúng (`len(code) <= 1` trả về `True` cho cả chuỗi rỗng và chuỗi 1 ký tự).
  * **Phần ghép:** Đúng (nếu `code[0] != code[-1]` trả về `False`; nếu bằng nhau thì trả về kết quả đối xứng của `code[1:-1]`).
  * **Tiến về cơ sở:** Đúng (mỗi bước cắt `code[1:-1]` giảm 2 ký tự, tiến về độ dài $0$ với chuỗi chẵn và độ dài $1$ với chuỗi lẻ).

* **Với mã độ dài $k$ ($k \ge 0$):**

  * `reverse_code(code)` thực hiện $k + 1$ lời gọi (từ độ dài $k$ giảm dần $1$ ký tự đến $0$).
  * `is_symmetric(code)` trong trường hợp đối xứng thực hiện khoảng $\lfloor k / 2 \rfloor + 1$ lời gọi (giảm dần $2$ ký tự mỗi bước).

* **Với mã dài 5.000 ký tự:** Cả hai hàm đều chỉ cần tối đa khoảng $5.001$ lời gọi (hoặc $2.501$ lời gọi với `is_symmetric`), nằm trong giới hạn độ sâu đệ quy mặc định của Python (thường là $1000$ khung ngăn xếp — lưu ý nếu vượt ngưỡng giới hạn mặc định này có thể gặp `RecursionError` tùy cấu hình môi trường, dù độ dài mã giao dịch thực tế chỉ từ $1$ đến $20$ ký tự).

Thêm bình luận
