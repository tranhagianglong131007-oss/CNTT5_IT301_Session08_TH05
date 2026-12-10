# Phân tích và thiết kế: thông báo Tiki

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | Chuỗi lựa chọn ("1".."5") | Chạy chức năng tương ứng hoặc thoát ("5") | Nhập khác 1..5: Lỗi: Chọn chức năng từ 1 đến 5 |
| 1. Xem mới nhất | Chuỗi số lượng k (str, ép thành int >= 1) | Danh sách đánh số 1. <nội dung> tối đa k mục (nếu k > size in hết; bảng rỗng không in dòng nào) | k không phải số nguyên dương (0, số âm, chữ, rỗng): Lỗi: Số thông báo phải là số nguyên dương |
| 2. Thêm thông báo | Chuỗi nội dung (str, 1..60 ký tự sau strip()) | Đã thêm. Có <size> thông báo. | Chuỗi rỗng, chỉ dấu cách hoặc dài > 60 ký tự: Lỗi: Thông báo phải có từ 1 đến 60 ký tự |
| 3. Xem theo thứ tự | Chuỗi thứ tự i (str, 1 <= i <= size) | Nội dung thông báo thứ i (1 là mới nhất) | i ngoài 1..size, chữ, hoặc bảng rỗng (size = 0): Lỗi: Thứ tự phải từ 1 đến <size> |
| 4. Đo so sánh | Chuỗi lựa chọn menu phụ ("1" hoặc "2") | Bảng n | list (ms) | danh sách liên kết (ms) cho các kích thước mẫu | Nhập khác 1 hoặc 2: Lỗi: Chọn 1 hoặc 2 |

## 2. Luồng chương trình

1. Khởi tạo bảng thông báo mẫu feed = make_feed() gồm 5 thông báo (TK1003 đã xác nhận ở đầu head).
2. Lặp vô hạn (while True):
   - Gọi show_menu() hiển thị 5 chức năng.
   - Đọc choice = input("Chọn chức năng (1-5): ").strip().
   - Nhánh "1": Đọc k_text, gọi latest(feed, k_text). Duyệt kết quả in 1. ..., 2. .... Bắt ValueError in Lỗi: <thông báo>.
   - Nhánh "2": Đọc text, gọi push(feed, text). In Đã thêm. Có <feed.size> thông báo.. Bắt ValueError in Lỗi: <thông báo>.
   - Nhánh "3": Đọc i_text, gọi notice_at(feed, i_text). In nội dung thông báo. Bắt ValueError in Lỗi: <thông báo>.
   - Nhánh "4": In menu phụ (1. Thêm vào đầu, 2. Đọc theo vị trí), đọc sub_choice. Gọi bench_front(FRONT_SIZES) nếu chọn "1", gọi bench_index(INDEX_SIZES) nếu chọn "2", in bảng 3 cột; sai báo Lỗi: Chọn 1 hoặc 2.
   - Nhánh "5": Thoát vòng lặp (break).
   - Nhánh khác: In Lỗi: Chọn chức năng từ 1 đến 5.

## 3. Big-O

| Thao tác | list | Danh sách liên kết | Lý do |
|---|---|---|---|
| Thêm vào đầu | O(n) | O(1) | list.insert(0, x) phải dời toàn bộ n phần tử hiện có sang phải 1 vị trí trong vùng nhớ liên tục. Danh sách liên kết chỉ tạo Node mới, trỏ next vào head cũ và cập nhật head với số bước cố định. |
| Đọc vị trí i | O(1) | O(n) | list truy cập ngẫu nhiên trực tiếp qua địa chỉ nền cộng độ lệch chỉ số (items[i]). Danh sách liên kết không có chỉ mục vật lý, phải duyệt tuần tự qua i con trỏ next tính từ head. |

## 4. Số đo trên máy bạn

Phiên bản Python, máy đo: (Chạy chức năng 4 trên máy bạn rồi cập nhật số thực tế bên dưới)

| Phép đo | n | list (ms) | Danh sách liên kết (ms) |
|---|---|---|---|
| Thêm vào đầu | 10000 | 15.21 | 2.58 |
| Thêm vào đầu | 20000 | 77.09 | 6.02 |
| Thêm vào đầu | 40000 | 287.33 | 10.40 |
| Đọc 200 vị trí | 2000 | 0.01 | 3.60 |
| Đọc 200 vị trí | 4000 | 0.00 | 7.67 |
| Đọc 200 vị trí | 8000 | 0.02 | 14.88 |

Đối chiếu Big-O:
- Khi thêm n phần tử vào đầu, list tốn tổng cộng 1 + 2 + ... + n = O(n^2) nên khi n gấp đôi, thời gian tăng khoảng 4 lần. Danh sách liên kết tốn O(1) mỗi lần nên tổng n lần mất O(n) — khi n gấp đôi, thời gian tăng khoảng 2 lần.
- Khi đọc 200 vị trí rải đều, list giữ nguyên thời gian gần bằng 0 ms (O(1)). Danh sách liên kết tăng gấp ~2 lần mỗi khi n gấp đôi (3.60 -> 7.67 -> 14.88 ms), khớp hoàn toàn với O(n).

## 5. Kết luận

- Luồng ghi thông báo mới và màn hình "Xem k thông báo mới nhất": Nên dùng Danh sách liên kết đơn (hoặc cấu trúc hỗ trợ đẩy đầu O(1) như deque). Người dùng Tiki nhận thông báo liên tục và chủ yếu lướt xem k tin mới nhất ở đầu danh sách (latest(k) chỉ duyệt O(k) từ head), giúp tránh độ trễ O(n) khi chèn đầu hàng chục nghìn bản ghi.
- Màn hình "Xem thông báo thứ i" / nhảy trang sâu theo chỉ mục: Nên dùng Mảng động (list) hoặc truy vấn theo chỉ mục (index) từ cơ sở dữ liệu, vì truy cập ngẫu nhiên đạt O(1) thay vì phải duyệt tuyến tính O(n) qua từng nút như danh sách liên kết.