# Nhiệm vụ: Kiểm thử Học Lái Xe & Cổng Đăng Ký Trung Tâm Đối Tác

Kiểm tra chuyên sâu phân hệ **Học & Bổ túc lái xe** và **Đăng ký Trung tâm đối tác** (trên Mobile App và trên Web `https://rydex.vn`):

1. **Học & Bổ túc lái xe (`/driving-academy`):**
   - Chuyển mượt giữa 3 tab: **Bổ túc tay lái · Học bằng mới · Của tôi**.
   - Dùng thanh tìm kiếm và các bộ lọc (Tỉnh/Thành, hạng bằng theo Luật 36/2024/QH15: A1, A, B1 mới, B tự động, B số sàn, C1...).
   - Mở modal **Phân hạng GPLX mới 2025** → đọc kỹ và đóng lại.
   - Mở 1 **Trung tâm sát hạch** → kiểm tra bảng học phí theo hạng, mức giảm dự kiến khi lấy mã `RYD-XXXXXX`, checkbox đồng ý PDPL.
   - Mở 1 **Giáo viên dạy thực hành** → chọn xe học viên vs xe giáo viên, đổi số giờ tập và kỹ năng, kiểm tra phí giữ lịch 15%.
   - Kiểm tra 2 thẻ CTA cuối trang: **Đăng ký Giáo viên** và **Đăng ký Trung tâm**.
2. **Cổng Đăng ký Trung tâm đối tác (`/partner/driving-center`):**
   - Xác nhận truy cập công khai KHÔNG bị chuyển hướng sang trang đăng nhập `/auth`.
   - Cuộn qua toàn bộ 3 khối form:
     - Khối 1: Tên trung tâm, MST, Số Giấy phép, Cơ quan cấp (mặc định Sở Xây dựng), Tỉnh/Phường, Hotline, Website, ô chọn tệp Giấy phép & Logo.
     - Khối 2: Chip chọn hạng đào tạo mới & nâng hạng, bảng nhập học phí từng hạng (lưu ý trên màn hình hẹp 360px–390px các hàng học phí và chip điểm nổi bật dài không được tràn ngang).
     - Khối 3: Bật/tắt công tắc **"Trao đổi trực tiếp mức ưu đãi & hoa hồng với Rydex"** → xác nhận 3 ô đề xuất thương mại ẩn/hiện đúng.
   - Chuyển sang tab **Tra cứu tiến độ** → kiểm tra ô nhập mã `TT-XXXXXX` và SĐT/Email hoạt động sạch.
3. **Quy tắc an toàn bắt buộc:**
   - Nếu thấy widget **Cloudflare Turnstile**, **KHÔNG** click hay giải thử thách anti-bot; chỉ ghi nhận vị trí và xem nó có bị tràn mép hay vỡ khung trên màn hình đang test không.
   - Trên `https://rydex.vn` live, **KHÔNG** gửi dữ liệu spam vào form thật.
