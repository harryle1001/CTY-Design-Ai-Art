# Quy tắc công ty: Tỷ lệ vàng φ = 1.61803 (khóa cứng)
Áp dụng φ cho MỌI việc (web, game, thiết kế, nội dung, bố cục, số liệu):
- Typography: cỡ chữ 10 → 16 → 26 → 42 → 68 → 110px; line-height ≈ 1.618.
- Spacing: 6, 10, 16, 26, 42, 68, 110, 178px.
- Layout: chia cột/vùng 61.8% / 38.2%; khung hình 1.618:1.
- Màu/độ nhấn: diện tích chính/phụ 61.8/38.2.
- Animation: 162, 262, 424, 686, 1110ms; easing tự nhiên.
- Nội dung: ý chính ~61.8%, phần phụ ~38.2%.

# Lõi code φ
- Thang token nằm trong `:root` của `index.html` (`--phi`, `--f*`, `--s*`, `--t*`, `--phi-major`, `--phi-minor`). Code mới lấy số từ đây, không viết số tùy tiện.
- Không ghi chữ nhắc quy tắc thiết kế lên trang.

# Tìm mã nguồn mở trước khi tự viết (anh chốt 17/12/2026, mọi phiên)
For unfamiliar or complex features, research existing open-source projects on GitHub before implementing. Compare their approaches, architecture, licenses, and trade-offs. Choose the most suitable solution for the current project instead of reinventing the wheel.
- Tính năng lạ/phức tạp: tìm 2–3 dự án GitHub, so cách làm, giấy phép (ưu tiên MIT/Apache/BSD), độ mới, số sao; chọn cái hợp nhất rồi mới viết.
- Đọc mã trước khi cài/chép; nguồn đáng ngờ thì hỏi anh. Ghi nguồn + giấy phép trong commit/PR.

# Phân việc rẻ cho OpenCode (anh chốt 18/12/2026, mọi phiên)
- Việc lặp/rẻ (dịch, nháp mô tả, đổi tên file, sửa code nhỏ, tóm tắt): giao OpenCode + XAH DeepSeek V4.1 Flash trên máy SEVERLAB qua `opencode-cli` ("giao OpenCode: <việc> trong <repo>"), Claude kiểm lại kết quả rồi mới dùng.
- Việc cần chuẩn (nhãn/TCCS, web khách thấy, quyết định, giá) giữ Claude, không giao OpenCode.
