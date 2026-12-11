# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 — Xem quầy | — | Mỗi thuốc một dòng; sau đó kích thước và số lần chép| Ô trống trong mảng không được in như thuốc |
| 2 — Nhập thuốc | string | Mã mới được thêm; mã đã có thì cộng số hộp và giữ nguyên tên cũ. | Mã sai; số hộp không phải số nguyên dương; tên mới rỗng; Quầy giữ nguyên khi lỗi |
| 3 — Tra cứu | string | Vị trí, tên, tồn kho và số mã đã so sánh. | Không thấy: `Không có thuốc này (so sánh <k> mã).` |
| 4 — Bán | string | Trừ tồn kho, báo số hộp còn lại | Không có mã; số lượng sai; bán vượt tồn. Quầy giữ nguyên khi lỗi |
| 5 — Thoát | — | In lời chào và kết thúc vòng lặp. | Lựa chọn ngoài 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo quầy mẫu, capacity ban đầu là 1.
2. In menu và đọc lựa chọn; nếu sai thì báo lỗi rồi quay lại menu.
3. Với mỗi thao tác, gọi hàm nghiệp vụ tương ứng; các lỗi dữ liệu được in ra và menu tiếp tục hoạt động.
4. Chỉ thoát vòng lặp khi chọn 5.

## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies tích lũy |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |


## 4. Tìm theo mã và Big-O

| Thao tác | Big-O | Lý do |
|---|---|---|
| append, không đổi vùng | `O(1)` | Ghi một ô theo chỉ số. |
| append, đổi vùng | `O(n)` | Tạo capacity gấp đôi và chép `n` phần tử đang dùng. |
| find | `O(n)` | Tìm tuần tự; mã đầu cần 1 so sánh, mã cuối hoặc không có cần `n`. |
| items | `O(n)` | Tạo danh sách mới gồm `size` phần tử, bỏ qua các ô trống. |
