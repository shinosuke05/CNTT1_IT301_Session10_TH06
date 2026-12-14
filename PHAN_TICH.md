# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem màn hình | Chọn menu '1' (str) | In từng đơn theo dạng <mã> \| <món> từ cũ nhất đến mới nhất, cuối cùng in Đang hiện <k>/6 đơn | Khi màn hình trống (0 đơn) chỉ in Đang hiện 0/6 đơn; sau khi thêm/xong đơn luôn cập nhật đúng số lượng <k>/6. |
| 2. Thêm đơn | Chọn menu '2', nhập tên món raw_dish (str) | Cấp mã JBxxx, thêm vào cuối phải của deque và in Đã thêm <mã>: <món>. | Bẫy 1 (đủ 6 đơn): in thêm dòng <mã cũ nhất> rời màn hình. (ví dụ JB001 rời màn hình.).<br>Bẫy 2 (vừa làm xong 1 đơn rồi thêm): còn chỗ trống nên không in dòng rời màn hình..<br>Bẫy 4 (món rỗng/khoảng trắng hoặc > 40 ký tự): in Lỗi: Tên món phải có từ 1 đến 40 ký tự, không tăng issued. |
| 3. Bếp làm xong đơn | Chọn menu '3', nhập mã đơn raw_code (str) | Chuẩn hóa mã (strip().upper()), xóa đơn khỏi board.orders và in Đã xong <mã>: <món>. | Bẫy 4 (mã viết thường/dư cách như ' jb004 '): vẫn tìm thấy và xóa bình thường.<br>Bẫy 4 (mã không tồn tại hoặc đã xong trước đó, như 'JB001', 'jb999'): in Lỗi: Đơn <MÃ> không có trên màn hình. |
| 4. Đo ba cách giữ N đơn gần nhất | Chọn menu '4' (str) | In tiêu đề n \| del items[0] (ms) \| cắt lát (ms) \| deque (ms) và 3 dòng kết quả cho $N \in \{1000, 2000, 4000\}$ với $m = 20.000$ | Bẫy 3 (ít hơn $N$ phần tử, $m < N$): cả ba hàm keep_last_ đều giữ nguyên toàn bộ $m$ phần tử theo đúng thứ tự thêm vào. |
| 5. Thoát | Chọn menu '5' (str) | In Bếp đóng ca. Tạm biệt! và kết thúc chương trình | Bẫy 4 (menu chính nhập sai, như 'x', '', '0'): in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và quay lại menu chính. |

## 2. Luồng chương trình
1. Khởi tạo trạng thái ban đầu board = make_board() gồm 5 đơn mẫu (JB001 đến JB005, board.issued = 5, maxlen = 6).
2. Vào vòng lặp while True:
   - Gọi show_menu() in menu 5 chức năng.
   - Đọc choice = input("Chọn chức năng (1-5): ").strip().
   - Nếu choice == "1":
     - Duyệt qua từng (code, dish) trong board.orders và in f"{code} | {dish}".
     - In f"Đang hiện {len(board.orders)}/{SCREEN_SIZE} đơn".
   - Nếu choice == "2":
     - Đọc chuỗi raw_dish = input("Món: ").
     - Gọi new_order, dropped = add_order(board, raw_dish) trong khối try ... except ValueError:
       - Bên trong add_order: chuẩn hóa dish = text.strip(); kiểm tra 1 <= len(dish) <= 40 (sai ném ValueError). Nếu len(board.orders) == 6, lưu đơn đầu bên trái board.orders[0] vào dropped trước khi gọi board.orders.append(new_order) (khi append, deque(maxlen=6) tự động đẩy board.orders[0] ra ngoài).
       - In Đã thêm <mã>: <món>.; nếu dropped is not None, in thêm <dropped[0]> rời màn hình..
       - Nếu bắt được ValueError, in Lỗi: <thông báo>.
   - Nếu choice == "3":
     - Đọc chuỗi raw_code = input("Mã đơn đã xong: ").
     - Gọi done_order = finish(board, raw_code) trong khối try ... except ValueError:
       - Bên trong finish: chuẩn hóa target_code = text.strip().upper(), duyệt tìm đơn có order[0] == target_code, gọi board.orders.remove(order) và trả về đơn đó; không thấy thì ném ValueError(f"Đơn {target_code} không có trên màn hình").
       - In Đã xong <mã>: <món>.; nếu lỗi, in Lỗi: <thông báo>.
   - Nếu choice == "4":
     - Gọi bench_window((1000, 2000, 4000)) đo thời gian chạy của keep_last_del, keep_last_slice, keep_last_deque với $m = 20.000$ và in bảng kết quả.
   - Nếu choice == "5":
     - In Bếp đóng ca. Tạm biệt! và break kết thúc chương trình.
   - Trường hợp khác:
     - In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5..

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo N) | m lần thêm |
|---|---|---|
| del items[0] | $O(N)$ (khi đã đủ $N$ phần tử, xóa đầu mảng phải dịch $N - 1$ phần tử còn lại sang trái 1 ô; trước khi đầy là $O(1)$) | $O(m \cdot N)$ (với $m \gg N$, cụ thể tốn khoảng $(m - N) \cdot N$ lượt dịch phần tử) |
| cắt lát | $O(N)$ (mỗi lần thêm xong lại sao chép $N$ phần tử cuối ra một list mới bằng items[-n:] và giải phóng list cũ) | $O(m \cdot N)$ (tốn khoảng $m \cdot N$ phép sao chép và cấp phát bộ nhớ liên tục nên chậm nhất) |
| deque(maxlen) | $O(1)$ (chèn vào đầu phải và tự bỏ đầu trái bằng cập nhật con trỏ khối, không dịch chuyển hay sao chép mảng) | $O(m)$ (tuyến tính theo tổng số phần tử $m$, hoàn toàn không phụ thuộc vào độ lớn của cửa sổ $N$) |

Phiên bản Python, máy đo: Python 3.12, Windows 11 (Acer Nitro 5, đo bằng timeit.repeat với $m = 20.000$ phần tử):

| N | del items[0] (ms) | cắt lát (ms) | deque (ms) |
|---|---|---|---|
| 1.000 | 3.1 | 15.8 | 0.6 |
| 2.000 | 5.2 | 29.4 | 0.6 |
| 4.000 | 8.5 | 78.2 | 0.6 |

## 4. finish và kết luận
 Vì sao finish dùng remove trên deque vẫn chấp nhận được với màn hình 6 đơn:
   Thao tác board.orders.remove(order) phải duyệt tuần tự từ đầu trái sang phải để tìm đúng đối tượng order, sau đó dịch chuyển các phần tử phía sau trong khối bộ nhớ của deque, nên độ phức tạp lý thuyết là $O(N)$ theo kích thước màn hình $N$.
   Tuy nhiên, màn hình bếp Jollibee chỉ hiển thị cố định $N = 6$ đơn (SCREEN_SIZE = 6). Với $N = 6$, vòng lặp duyệt và remove chỉ thực hiện tối đa $6$ bước so sánh, tốn vài trăm nano-giây — gần như bằng $0$ và hoàn toàn không ảnh hưởng đến trải nghiệm bấm nút của đầu bếp.

 Nếu $N$ là $100.000$ thì sao:
   Nếu $N = 100.000$, mỗi lần gọi finish sẽ phải duyệt qua tới $100.000$ phần tử và dịch chuyển hàng chục nghìn phần tử bên trong khối liên kết của deque ($O(N)$), khiến thao tác xóa một đơn ở giữa danh sách trở nên rất chậm nếu gọi liên tục.
   Khi đó, để xóa theo mã đơn nhanh hơn, cần kết hợp thêm một bảng băm (dict) ánh xạ mã_đơn -> node cùng danh sách liên kết đôi tự cài đặt (tương tự cấu trúc LRU Cache) để đạt $O(1)$ cho cả thêm, đẩy đơn cũ và xóa đơn bất kỳ.

 Kết luận cho Jollibee:
   Màn hình bếp ($N = 6$): Dùng deque(maxlen=6) kết hợp remove trong finish là giải pháp tối ưu nhất vì mã nguồn ngắn gọn, tự động đẩy đơn cũ nhất ở $O(1)$ khi đầy và thao tác xóa với $N = 6$ là tức thì.
   Hệ thống báo cáo chuỗi ($N$ hàng nghìn sự kiện gần nhất): Phải chuyển từ cách dùng list (del items[0] hoặc cắt lát items[-n:]) sang collections.deque(maxlen=N) để giảm độ phức tạp từ $O(m \cdot N)$ xuống $O(m)$, giúp xử lý hàng chục nghìn sự kiện trong chưa tới $1\text{ ms}$.