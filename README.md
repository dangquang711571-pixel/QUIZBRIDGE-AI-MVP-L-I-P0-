# Antigravity Minimal Workflow Template

Bộ khung tối giản giúp kiểm soát phạm vi code và theo dõi mức tiêu thụ quota khi phát triển dự án cá nhân.

## Cách dùng cho dự án mới
1. Trên GitHub, bấm **Use this template** để tạo repo mới và clone về máy.
2. Mở dự án trong IDE và kiểm tra xem Agent có tự nạp `AGENTS.md` ở thư mục gốc không (nếu IDE yêu cầu đặt trong thư mục rules riêng, di chuyển tệp này vào đúng đường dẫn).
3. Copy mẫu trong thư mục `prompts/` theo đúng giai đoạn: `plan.md` → `execute.md` → `debug.md`.

## Checklist trước khi code
- [ ] Kiểm tra `Settings > Models`: xác nhận đúng gói tài khoản, danh sách mô hình khả dụng và các thanh quota hiện tại.
- [ ] Kiểm tra công tắc **Enable AI credit overages** (tắt nếu không muốn phát sinh phí ngoài gói).
- [ ] Đặt mô hình mặc định ở mức Nhẹ hoặc Cân bằng; không bật chế độ đa agent (Swarm/Multi-agent) làm mặc định.
- [ ] Tạo **Git checkpoint** (commit trạng thái ổn định) trước mọi thay đổi quan trọng.
- [ ] Khi đổi sang công việc không liên quan: mở phiên chat mới. Nếu vẫn làm tiếp cùng một tác vụ dài: dùng `/compact` (nếu phiên bản app/CLI hỗ trợ).

## Chọn nhóm mô hình theo năng lực (không neo tên cứng)
| Nhóm mô hình | Khi nào dùng |
| :--- | :--- |
| **Mạnh (High / Thinking)** | Thiết kế kiến trúc, bảo mật, logic phức tạp, chẩn đoán lỗi khó chưa rõ nguyên nhân. |
| **Cân bằng (Medium)** | Viết tính năng theo kế hoạch đã duyệt, tích hợp API, viết script, viết test. |
| **Nhẹ (Low / Fast)** | Chỉnh CSS/giao diện đơn giản, đổi chữ, giải thích code, viết tài liệu. |
| **Không dùng AI** | Đổi tên hàng loạt (Find & Replace), format code, chạy lệnh build/lint/test cục bộ. |

## Nhật ký đo thực tế quota (Thực hiện 30 phút đầu)
*Chụp màn hình gói và các thanh quota trước khi chạy. Thử 2 tác vụ nhỏ tương đương trên 2 mức mô hình khác nhau (lặp lại 2 lần) để tự kiểm chứng xem các thanh quota có dùng chung không và mức chênh lệch thực tế.*

| Ngày/Giờ | Tác vụ thử nghiệm | Mô hình & mức Thinking | Thanh quota bị trừ | Trước (%) | Sau (%) | Chênh lệch (%Δ) | Chu kỳ reset ghi nhận (5h / Tuần) |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| | Tác vụ mẫu 1 | | | | | | |
| | Tác vụ mẫu 2 | | | | | | |
| | Lặp lại tác vụ 1 | | | | | | |
| | Lặp lại tác vụ 2 | | | | | | |
