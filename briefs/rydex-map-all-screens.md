# Nhiệm vụ: Khám phá & Lập bản đồ toàn bộ màn hình Rydex (71 routes)

Đây là ứng dụng thuê xe tự lái & học lái xe **Rydex** (100% tiếng Việt, chạy với dữ liệu giả lập `mock` trong lần kiểm thử này).

## Mục tiêu
1. Đi qua **mọi màn hình công khai và mọi màn hình của các vai trò** có thể truy cập từ:
   - Thanh điều hướng đáy (Khám phá · Thuê xe · Chuyến đi · Tài khoản)
   - Bản đồ xe & Chi tiết xe (ảnh, lịch, bản đồ, tiện nghi, đánh giá)
   - Chuyến đi (Chờ duyệt · Thanh toán · Hợp đồng điện tử · Checklist nhận/trả xe · Gia hạn · Đối soát · Tranh chấp · Nhắn tin · Đánh giá)
   - Nút **Chuyển vai trò (Khách ↔ Chủ xe)** trong Tài khoản / Dock nổi → Tổng quan chủ xe, Xe của tôi, Đăng xe mới, Lịch giá/Khả dụng/Giấy tờ, Sao kê thu nhập, Tra cứu phạt nguội
   - **Học & Bổ túc lái xe** (Bổ túc tay lái · Học bằng mới · Của tôi · Đăng ký Giáo viên · Cổng đăng ký Trung tâm)
   - Mục **Quản trị Admin** (nếu tài khoản mock hiện tại có vai Admin): Duyệt KYC, Duyệt xe, Tranh chấp, Hoàn tiền/Hỗ trợ, Khuyến mãi, Đánh giá, Banner, Học & Bổ túc.
2. Ở **mỗi màn hình**, hãy kiểm tra kỹ:
   - Mọi nút bấm, tab, modal/sheet có mở và đóng sạch sẽ không?
   - Có nút nào bấm không phản hồi, dẫn tới màn trắng, hoặc màn hình cụt đường quay lại?
   - Chữ tiếng Việt có bị cắt, đè lên nhau, tràn mép ngang, hoặc sai font/tiêu đề chưa dịch sang tiếng Việt?
   - Bàn phím ảo có che mất ô nhập hoặc nút Gửi dưới đáy?
   - Danh sách trống (Empty) / báo lỗi có nút hành động rõ ràng?

## Ghi chú an toàn
- Nếu gặp widget **Cloudflare Turnstile** trên Web, **KHÔNG** cố giải hay click vượt anti-bot; chỉ quan sát nó hiển thị đúng khung và không tràn mép.
- Chụp ảnh màn hình rõ cho mọi lỗi tìm thấy và phân loại theo mức độ (P0 crash/mất chức năng · P1 che nút/vỡ nặng · P2 cắt chữ/thẩm mỹ · P3 nhỏ).
