# Word EN Studio — UI/UX Optimization V1.0

## Đánh giá và ưu tiên
- Bản UD đã có sidebar thu gọn và các nhóm thiết lập. Giữ lại cơ chế hiện có.
- Màu, tỷ lệ, card và tab giữa hai ứng dụng chưa thống nhất; vùng học cần ưu tiên hơn thống kê và quản trị.
- Cấp 1: nghĩa, đáp án, phiên âm, ô nhập, kiểm tra, flashcard, bảng luyện dịch.
- Cấp 2: chọn bài/chủ đề, điều hướng từ, phát âm, tiến độ.
- Cấp 3: quản lý bài, thiết lập giọng, nhập dữ liệu, đặt lại, sao lưu.

## Design system
Nền #f5f7f6, bề mặt trắng, chữ #182d27, chữ phụ #53665f, nhấn #176b52, viền #dce4e1, nguy hiểm #a12d29. Spacing 4/8/12/16/24/32 px. Sidebar 244 px desktop; vùng học linh hoạt; tab 4 cột desktop, 2 cột dưới 900 px; một cột nội dung dưới 760 px. Nghĩa 24–34 px, chữ nhập 20–22 px, chữ phụ 12–14 px. Focus rõ, giảm chuyển động, vùng bấm chính trên mobile 44 px. Bảng dịch giữ cuộn ngang cục bộ khi cần để không mất cột.

## Triển khai
CSS lớp ngoài tài khoản và lớp HTML Base64 bên trong iframe; giảm card lồng, thống kê gọn, phân cấp nút, tab, flashcard, ô nhập. Giữ cơ chế thu gọn gốc. EN mở nhóm thiết lập thường dùng mặc định. Không sửa JavaScript nghiệp vụ, cấu trúc dữ liệu, APP_ID, Supabase hoặc module chữ Hán. Chỉ đổi cache version PWA.

## Kiểm tra
- Đối chiếu toàn bộ ID và nội dung script trước/sau trong cả lớp ngoài và iframe: đạt.
- Node --check script nội bộ, script lớp ngoài, service worker: đạt.
- Phân tích cú pháp CSS cấp stylesheet: đạt.
- Chromium chặn mở file thử nghiệm (ERR_BLOCKED_BY_ADMINISTRATOR); chưa kiểm tra trực quan, tương tác thực tế, mobile thật, đăng nhập, đồng bộ, audio và chữ Hán trực tuyến. Cần kiểm tra sau triển khai.
