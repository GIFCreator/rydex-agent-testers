# Nhiệm vụ: Kiểm thử E2E Vai Chủ Xe & Quản Trị Admin (Owner & Admin Flows)

Hãy kiểm tra toàn bộ luồng dành cho **Chủ xe** và **Quản trị viên** trong Rydex:

1. **Chuyển vai Khách ↔ Chủ xe:**
   - Mở Tài khoản → chuyển sang chế độ **Chủ xe** (hoặc dùng nút/dock chuyển vai). Xác nhận thanh điều hướng và trạng thái vai trò giữ ổn định khi chuyển qua lại giữa các màn.
2. **Quản lý đội xe & Đăng xe mới:**
   - Mở **Xe của tôi** → chạm menu hành động trên một xe (`OwnerCarActionsSheet`) → lần lượt kiểm tra: Sửa xe, Lịch khả dụng (chọn/bỏ chọn ngày khoá lịch), Giá theo mùa/cuối tuần, Giấy tờ xe (Đăng ký/Đăng kiểm/Bảo hiểm).
   - Mở **Đăng xe cho thuê** → điền thử các trường Ô tô và Xe máy (lưu ý Xe máy phải ẩn hộp số bán tự động), kiểm tra bàn phím ảo không che nút Tiếp tục/Lưu.
3. **Xử lý yêu cầu đặt xe & Bàn giao:**
   - Từ **Tổng quan Chủ xe**, mở một yêu cầu chờ duyệt → kiểm tra thẻ thông tin khách, thử nút Chấp nhận / Từ chối / Đối giá (và kiểm tra đơn quá hạn SLA 3h xem các nút đã khoá chưa).
   - Mở màn **Giao xe cho khách** & **Nhận lại xe** → kiểm tra các ô ảnh checklist, 2 khối phán quyết thời điểm bàn giao & mức xăng/pin, thêm phụ phí đối soát.
4. **Tài chính Chủ xe:**
   - Mở **Sao kê thu nhập** (`owner-wallet`) → đi qua 3 tab Hiệu suất · Thống kê theo kỳ · Sao kê 3 luồng + mục Nghĩa vụ thuế 2026 (ngưỡng 1 tỷ/năm).
   - Mở **Tra cứu phạt nguội** (`owner-traffic-fines`).
5. **Màn Quản trị Admin (nếu tài khoản hiện tại có quyền Admin):**
   - Kiểm tra trang Tổng quan Admin và 9 màn con (Duyệt KYC, Duyệt xe, Tranh chấp, Hoàn tiền/Hỗ trợ, Đánh giá, Mã khuyến mãi, Banner, Học & Bổ túc — đặc biệt tab **Hồ sơ TT** mới).

Báo cáo rõ mọi trường hợp mất dữ liệu, nút bấm trùng/vô hiệu, hoặc hiển thị khó đọc ở mù màu / chữ lớn / Dark Mode.
