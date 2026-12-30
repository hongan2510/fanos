# AGENTS.md

Quy tắc cho mọi AI agent làm việc trong repo này. Yêu cầu gốc: `docs/MASTER_PROMPT.md`.

## Trước khi làm

1. Đọc `PROGRESS.md`, sau đó chỉ đọc phần liên quan trong `PROJECT_SPEC.md`.
2. Kiểm tra code hiện có liên quan đến task.
3. Nêu mục tiêu, file cần sửa và acceptance criteria.
4. Hỏi nếu có quyết định quan trọng chưa được chốt.

## Trong khi làm

- Làm từng task nhỏ, minimal diffs. Không viết lại cả file nếu chỉ sửa một phần.
- Tái sử dụng components và utilities. Không thêm dependency không cần thiết.
- Không tự đổi architecture hoặc scope. Danh sách Out of Scope: mục 7 của Master Prompt.
- Phân biệt rõ demo data và real implementation.
- Không đọc `node_modules`, build output hoặc generated files nếu không cần.
- Không tự deploy, push hoặc chạy thao tác phá hủy dữ liệu.

## Quy tắc bắt buộc

- Tiền dùng `numeric` trong database, không dùng float. Luôn lưu kèm currency và tỷ giá tại thời điểm giao dịch.
- Giá trị chưa biết là `null` và hiển thị "Chưa rõ", không bao giờ là 0.
- Mọi bảng dữ liệu cá nhân phải bật Row Level Security.
- Validate ở cả client và server.
- API keys chỉ nằm trong environment variables phía server. Không commit `.env*` (trừ `.env.example`).
- Dữ liệu do AI trích xuất chỉ được lưu sau khi người dùng xác nhận.
- URL do người dùng nhập phải qua kiểm tra SSRF trước khi server fetch.
- Màu lấy từ design tokens, không hardcode trong component.

## Sau mỗi task

1. Chạy kiểm thử liên quan, báo cáo kết quả thật và vấn đề còn lại.
2. Cập nhật `PROGRESS.md` (ngắn gọn).
3. Đề xuất commit message và bước tiếp theo.

Chỉ chuyển phase khi chủ dự án xác nhận. Trả lời bằng tiếng Việt, giữ thuật ngữ kỹ thuật tiếng Anh.
