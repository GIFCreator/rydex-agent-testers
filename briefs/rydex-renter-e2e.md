# Nhiệm vụ: Kiểm thử E2E Trọn Vòng Đời Khách Thuê Xe (Renter End-to-End)

Kiểm tra toàn bộ hành trình khách thuê xe tự lái trên ứng dụng **Rydex**:

1. **Khám phá & Lọc xe:**
   - Mở Trang chủ → thử chọn Tỉnh/Thành, ngày nhận/trả xe → sang tab **Thuê xe**.
   - Bật/tắt bộ lọc (Ô tô vs Xe máy, Hộp số, Giá, Đặt nhanh, Giao xe) → kiểm tra kết quả cập nhật đúng và nút **Xoá bộ lọc** hoạt động.
   - Mở **Bản đồ**, chạm các ghim giá và mở thẻ xe.
2. **Chi tiết xe & Tính giá:**
   - Mở chi tiết 1 Ô tô và 1 Xe máy. Xem thư viện ảnh, tiện nghi, chính sách thế chấp, quy định xe và vòng vị trí tương đối (~500m). Đảm bảo **KHÔNG** lộ biển số hay địa chỉ chi tiết trước khi đặt cọc.
   - Mở bảng chọn ngày giờ (`react-native-calendars`) → kiểm tra trên màn hình nhỏ hoặc cỡ chữ lớn có bị cắt nút Xác nhận / hàng chọn giờ hay không.
3. **Đặt xe & Thương lượng giá:**
   - Thử mở màn **Đề nghị giá** (nếu xe bật thương lượng) → nhập mức giảm trong biên cho phép (≤ 10%) và thử vượt 10% xem thông báo chặn.
   - Thử màn **Đặt xe** → bật giao xe tận nơi, chọn tiện ích thêm, áp mã ưu đãi, kiểm tra bảng phân tích phí 20% payOS & 80% trả chủ xe.
4. **Chuyến đi, Hợp đồng & Sau chuyến:**
   - Sang tab **Chuyến đi** → đi qua cả 3 mục **Đang hoạt động / Sắp tới / Lịch sử**.
   - Mở lần lượt: màn **Thanh toán** (kiểm tra đồng hồ đếm ngược), **Hợp đồng điện tử** (đọc điều khoản + thử vùng ký tay `SignaturePad`), **Checklist nhận/trả xe**, **Đối soát sau chuyến**, **Nhắn tin** (thử nhập số điện thoại trong đoạn chat đơn chưa cọc xem có chặn đúng), và **Đánh giá**.
5. **Tài khoản & Xác minh:**
   - Kiểm tra Yêu thích (thả/bỏ tim), Sổ địa chỉ, Tài khoản nhận tiền hoàn, Điểm tín nhiệm, Cài đặt thông báo, Hỗ trợ.

Ghi lại kèm ảnh màn hình bất kỳ bước nào bị kẹt, tràn chữ, che nút hoặc hiện chữ tiếng Anh/dịch lỗi.
