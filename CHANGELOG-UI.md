# UI Layout Optimizer 1.1

- Tối ưu phân cấp chữ, khoảng cách, nút bấm, bố cục rộng hơn cho nội dung học.
- Thu gọn thanh bên; trên điện thoại mặc định đóng. Ghi nhớ trạng thái theo kích thước màn hình và trạng thái các nhóm thu gọn trên trình duyệt, không đưa thiết lập UI vào dữ liệu đồng bộ.
- Các nhóm quản lý bài học, thiết lập, phát âm, nhập dữ liệu và danh sách từ có thể mở/đóng.
- Chế độ tập trung giữ nguyên chế độ học đang chọn; thoát để truy cập điều hướng, danh sách và thiết lập.
- Giữ nguyên hai script nghiệp vụ trong iframe, các ID cũ, khóa dữ liệu, logic xác thực và đồng bộ; chỉ bổ sung script UI và CSS/HTML bố cục.
- Tăng phiên bản cache SW v1.0.1; các file index2–index10 là bản cũ, không chỉnh sửa.

## Kiểm tra
- Đạt: kiểm tra cú pháp JavaScript bằng Node, các ID gốc vẫn tồn tại và không trùng, hai script nghiệp vụ gốc giống hệt.
- Chưa kiểm tra tương tác trình duyệt: Chromium trong môi trường kiểm thử chặn điều hướng (ERR_BLOCKED_BY_ADMINISTRATOR). Chưa kiểm tra trực tiếp Supabase, âm thanh, PWA hoặc thiết bị thật.
- Trước khi triển khai chính thức: kiểm tra đăng nhập, mở ứng dụng, 4 tab học, đóng/mở sidebar và nhóm thiết lập, Focus Mode, nhập/xuất CSV/XLSX, lưu và đồng bộ dữ liệu, kích thước điện thoại.
