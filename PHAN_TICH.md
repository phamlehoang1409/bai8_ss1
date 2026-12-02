Phân tích lỗi: xem lịch sử đơn hàng theo trang

1. Công thức số trang
7 // 3 = 2 (thiếu 1 trang cho đơn cuối còn dư).
Công thức làm tròn lên chỉ dùng số nguyên: (n_orders + size - 1) // size.
Kiểm tra với size = 3:
6 đơn: 6 // 3 = 2, công thức đúng = (6 + 3 - 1) // 3 = 2.
7 đơn: 7 // 3 = 2, công thức đúng = (7 + 3 - 1) // 3 = 3.
0 đơn: 0 // 3 = 0, công thức đúng = (0 + 3 - 1) // 3 = 0.

2. start của trang 1 và công thức đúng
Với trang 1, mã cũ tính start = 1 * 3 = 3.
Trong newest_first, đơn mới nhất (DH8007) nằm ở vị trí 0, nên start = 3 làm bỏ qua 3 đơn mới nhất và bắt đầu từ DH8004.
Sửa công thức: start = (page - 1) * size.

3. Vì sao trang 0 hiện đơn và điều kiện cần kiểm tra
Khi page = 0, start = 0 * 3 = 0 nên newest_first[0:3] trả về 3 đơn mới nhất.
Cần kiểm tra page >= 1 (và size > 0, không vượt quá tổng số trang) trước khi lấy đơn; nếu sai thì trả về [].

4. Bộ nhớ phụ của orders[::-1]
Với khách có 50.000 đơn, orders[::-1] tạo thêm một list mới gồm 50.000 phần tử.
Bộ nhớ phụ của get_page hiện tại là O(n).

5. Vị trí đơn mới nhất của trang page và chạy tay trang 2
Trong orders có n phần tử (cũ đến mới), đơn mới nhất của trang page nằm ở chỉ số start = n - 1 - (page - 1) * size; duyệt lùi tối đa size phần tử.
Chạy tay trang 2 (n = 7, size = 3, page = 2): start = 7 - 1 - (2 - 1) * 3 = 3, stop = max(-1, 3 - 3) = 0.
Lượt 1: i = 3, thêm DH8004.
Lượt 2: i = 2, thêm DH8003.
Lượt 3: i = 1, thêm DH8002.
Kết quả trang 2: ['DH8004', 'DH8003', 'DH8002'].

6. Bảng độ phức tạp của get_page
Trước khi sửa: Thời gian O(n), Bộ nhớ phụ O(n).
Sau khi sửa: Thời gian O(size), Bộ nhớ phụ O(size).
