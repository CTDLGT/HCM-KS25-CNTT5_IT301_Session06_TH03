# Bài 3 · Dọn danh sách đơn Pharmacity

Bản tham khảo có hỗ trợ AI để ôn tập. Đề yêu cầu bản nộp ở mức AI-0.

## Đầu vào và đầu ra

| Chức năng | Đầu vào | Kết quả và trường hợp biên |
|---|---|---|
| Xem đơn | Danh sách đơn | Mỗi dòng có thứ tự, mã, trạng thái, tiền. Rỗng in “Chưa có đơn nào.” |
| Nhận đơn | Mã PC và bốn chữ số, tiền nguyên dương | Thêm đơn MOI vào cuối. Mã hoặc tiền sai báo lỗi trước khi thêm. |
| Hủy đơn | Mã đơn cần hủy | Đổi mọi đơn MOI cùng mã sang HUY, trả số đơn đã đổi. Báo lỗi khi mã sai dạng hoặc không có đơn đang chờ. |
| Bỏ đơn hủy | Danh sách hiện tại | Giữ thứ tự đơn MOI và trả số đã bỏ. Danh sách rỗng hoặc không có đơn hủy trả 0. |
| Gộp đơn | Danh sách hiện tại | Giữ đơn đầu mỗi nhóm trùng liền nhau, trả số đã bỏ. Hai mã giống nhau cách quãng được giữ. |
| Đảo thứ tự | Danh sách hiện tại | Đảo ngay trên list, danh sách rỗng và một phần tử giữ nguyên. |
| Thoát hoặc nhập sai | Lựa chọn ở menu | Chọn 5 để thoát. Lựa chọn sai ở menu nào báo lỗi của menu đó, rồi trở lại menu chính. |

Luồng CLI là tạo đơn mẫu, đọc menu, gọi hàm nghiệp vụ, in kết quả và lặp lại. Dọn danh sách đọc thêm một lựa chọn. Lỗi nghiệp vụ được xử lý ở menu, vì vậy nhập sai không làm gián đoạn các lượt tiếp theo.

## Chạy tay compact trên chín đơn mẫu

Các số là bốn chữ số cuối của mã PC. Chỉ số ghi là vị trí dành cho đơn MOI tiếp theo. Bảng ghi giá trị của chỉ số này ở đầu mỗi lượt. Một lần đổi hai ô tính hai phép gán vào list.

| Đọc | Ghi trước lượt | List sau lượt | Gán lũy kế |
|---:|---:|---|---:|
| 0 | 0 | 1001, 1002, 1003, 1003, 1004, 1005, 1005, 1005, 1006 | 0 |
| 1 | 1 | 1001, 1002, 1003, 1003, 1004, 1005, 1005, 1005, 1006 | 0 |
| 2 | 1 | 1001, 1003, 1002, 1003, 1004, 1005, 1005, 1005, 1006 | 2 |
| 3 | 2 | 1001, 1003, 1003, 1002, 1004, 1005, 1005, 1005, 1006 | 4 |
| 4 | 3 | 1001, 1003, 1003, 1002, 1004, 1005, 1005, 1005, 1006 | 4 |
| 5 | 3 | 1001, 1003, 1003, 1005, 1004, 1002, 1005, 1005, 1006 | 6 |
| 6 | 4 | 1001, 1003, 1003, 1005, 1005, 1002, 1004, 1005, 1006 | 8 |
| 7 | 5 | 1001, 1003, 1003, 1005, 1005, 1005, 1004, 1002, 1006 | 10 |
| 8 | 6 | 1001, 1003, 1003, 1005, 1005, 1005, 1006, 1002, 1004 | 12 |

Chạy thật xác nhận `compact` trả `(7, 12)`. Sau mỗi lượt, đoạn trước chỉ số ghi chứa các đơn MOI đã gặp theo thứ tự ban đầu. Đơn HUY được đẩy ra sau, list vẫn có chín ô cho đến khi cắt đuôi.

## Chi phí

Nếu xóa từng phần tử, các tham chiếu sau vị trí xóa phải dịch một ô. Với chín đơn mẫu, xóa đúng hai đơn hủy theo thứ tự cần dịch 7 rồi 4 tham chiếu. Trường hợp xấu nhất, xóa liên tục ở đầu khiến tổng lượt dịch là `(n-1) + (n-2) + ... + 1`, tức O(n²). Xóa trực tiếp khi đang duyệt còn có thể bỏ sót mục liền kề.

`compact`, `merge_duplicates` và đảo bằng hai chỉ số đều duyệt O(n), với O(1) biến làm việc. Khi bỏ hoặc gộp đơn, `del orders[k:]` chỉ chạy một lần, giải phóng phần đuôi và không dịch đoạn giữ lại. CPython có thể dùng vùng tạm để giải phóng các tham chiếu bị xóa. Danh sách bên ngoài vẫn giữ nguyên đối tượng. Gộp so mã mới với mã cuối cùng trong phần đã giữ, rồi tiếp tục duyệt theo thứ tự gốc.

## Kết quả kiểm thử

| Dữ liệu | Mong đợi | Chạy thực tế |
|---|---|---|
| 9 đơn mẫu, dồn đơn MOI | 7 giữ, 12 phép gán | 7 giữ, 12 phép gán |
| 9 đơn mẫu, bỏ HUY | Bỏ 2, còn 7 theo thứ tự ban đầu | Bỏ 2, còn 7 đúng thứ tự |
| 9 đơn mẫu, gộp liền kề | Bỏ 3, còn 6 | Bỏ 3, còn 6 |
| A, B, A | Gộp 0 | Gộp 0 |
| Danh sách rỗng hoặc một đơn | Bỏ 0 khi rỗng, đảo một đơn giữ nguyên | Đúng cả hai |
| 200.000 đơn xen kẽ MOI và HUY | Bỏ 100.000, còn 100.000 đúng thứ tự, dưới 2 giây | Đúng kết quả trong 0,0126 giây |
| Kịch bản menu gộp, hủy, bỏ, nhập sai | Còn 3 đơn sau khi dọn và báo lỗi đúng | Đạt theo bộ kiểm tra CLI |

Chạy `python -B kiem_tra.py` trong thư mục bài, đạt **7/7 mục**. Mốc 0,0126 giây chỉ tính thao tác dọn, sau khi đã dựng dữ liệu.
