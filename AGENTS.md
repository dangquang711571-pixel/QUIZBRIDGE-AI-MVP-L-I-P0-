# Quy tắc vận hành Agent (Tối ưu chất lượng & Quota)

## 1. Khoanh vùng phạm vi
- Chỉ đọc và chỉnh sửa các tệp được chỉ định hoặc thực sự liên quan trực tiếp đến yêu cầu.
- Không tự ý quét toàn bộ repository nếu chưa có lý do rõ ràng.
- Không tự mở rộng phạm vi công việc, không thêm tính năng ngoài yêu cầu.
- Không refactor các phần mã nguồn đang hoạt động ổn định.

## 2. Tách biệt Lập kế hoạch và Thực thi
- Với tác vụ ảnh hưởng nhiều tệp, thay đổi kiến trúc hoặc sửa lỗi chưa rõ nguyên nhân: **chưa sửa code ngay**. Hãy trình bày kế hoạch tối giản (tệp cần sửa, rủi ro, các bước làm, cách kiểm chứng) và chờ xác nhận.
- Ưu tiên giải pháp đơn giản, ít thay đổi nhất, hạn chế thêm thư viện/dependency mới.

## 3. Ngắt vòng lặp sửa lỗi (Bắt buộc)
- Nếu chạy lệnh hoặc sửa lỗi thất bại **2 lần liên tiếp**, dừng ngay lập tức.
- Không tự thử sửa ngẫu nhiên tiếp. Hãy báo cáo rõ:
  1. Nguyên nhân đã có bằng chứng (từ log/mã nguồn).
  2. Giả thuyết cần kiểm tra (lưu ý lỗi đường dẫn, quyền, môi trường trên Windows).
  3. Thông tin còn thiếu và đề xuất hướng xử lý ít rủi ro nhất.

## 4. Kiểm chứng và Báo cáo
- Sau khi sửa code, chạy lệnh build hoặc kiểm thử liên quan (ưu tiên kiểm thử tự động và chạy thử thực tế).
- Không dùng Agent cho tác vụ cơ học mà IDE/công cụ cục bộ làm tốt hơn (format code, đổi tên hàng loạt).
- Khi hoàn tất, báo cáo ngắn gọn gồm 3 mục: (1) Tệp đã sửa, (2) Kết quả build/test, (3) Vấn đề còn tồn tại (nếu có).
