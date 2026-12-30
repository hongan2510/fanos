# FanOS — Project Spec

> Bản nháp Phase 0, chờ duyệt. Yêu cầu gốc: `docs/MASTER_PROMPT.md`.

## 1. MVP

MVP là kết quả của Phase 2 và 3. Dùng được hoàn toàn khi không có AI.

| Module | MVP (Phase 3) | Để sau |
|---|---|---|
| Home | Tổng chi, ngân sách còn lại, chưa thanh toán, deadline gần nhất, 2 biểu đồ, Quick Add | — |
| Wallet | CRUD thu chi, ngân sách tháng/fandom, 6 loại tiền, Future Wallet, True Cost, xuất CSV | Xuất Excel |
| Orders | CRUD, cọc và thanh toán, 2 trạng thái tách riêng, ảnh, hóa đơn, chuyển sang Owned | — |
| Collection | Owned, Wishlist, Looking For, tìm kiếm, bộ lọc | — |
| Calendar | Month View, Agenda View, bộ lọc, tự lấy ngày từ Orders | Ngày từ Release Radar (Phase 4) |
| Discover | Trang giới thiệu "sắp có" | Smart Import, Merch Compare, Release Radar (Phase 4); Merch Lens (Phase 5) |
| Settings | Auth, profile, theme, ngôn ngữ vi/en, tiền tệ, múi giờ, xuất và xóa dữ liệu | Cài đặt thông báo (Phase 4) |

PWA và accessibility hoàn thiện ở Phase 6, nhưng contrast và responsive được kiểm tra từ Phase 1.

## 2. Sitemap

```text
/                     Landing (chưa đăng nhập)
/login  /signup  /reset-password
/home
/wallet               Giao dịch | Ngân sách | Future Wallet | Thống kê
/orders               Danh sách
/orders/new
/orders/[id]
/discover             import | compare | radar | lens
/collection           Owned | Wishlist | Looking For
/collection/[id]
/calendar             Month | Agenda
/settings             Profile | Giao diện | Tiền tệ & múi giờ | Thông báo | Dữ liệu
```

Mobile bottom navigation: Home, Wallet, Discover, Orders, More (Collection, Calendar, Settings).

## 3. User flows

1. **Ghi chi tiêu:** Quick Add → số tiền, tiền tệ, danh mục, fandom → lưu → Home cập nhật.
2. **Preorder:** Tạo order → nhập cọc và deadline → cọc thành giao dịch trong Wallet, phần còn lại vào Future Wallet, deadline vào Calendar.
3. **Trả nốt:** Order → thêm khoản thanh toán → tạo giao dịch Wallet, Future Wallet giảm tương ứng.
4. **Nhận hàng:** Đổi trạng thái vận chuyển thành "Đã nhận" → xác nhận → tạo item Owned.
5. **Wishlist → Orders → Owned:** "Đặt mua" từ Wishlist điền sẵn form order. Cùng một item đi qua cả luồng, không nhập lại.
6. **Smart Import (Phase 4):** Nhập screenshot, văn bản hoặc URL → AI trích xuất → người dùng sửa và xác nhận → lưu vào Orders, Wishlist hoặc Radar.

## 4. Architecture

Modular monolith trên Next.js App Router.

```text
src/
  app/            Routes, layouts, API route handlers
  modules/        home, wallet, orders, collection, calendar, discover, settings
                  (mỗi module: components, server, schema, tests)
  components/ui/  Design system dùng chung
  lib/            supabase, money, dates, i18n, validation
  styles/         Design tokens, themes
supabase/migrations/
```

- Đọc dữ liệu bằng Server Components; ghi bằng server actions có validate.
- Module chỉ gọi nhau qua hàm trong `server`, không query thẳng bảng của module khác.
- AI nằm sau một interface riêng (`modules/discover/server/ai`) để đổi provider được.

### Không tính trùng Wallet và Orders

`transactions` là nguồn duy nhất cho tiền **đã chi**. Một khoản thanh toán của order chính là một dòng `transactions` có `order_id`. Order không tự cộng vào tổng chi.

- **Đã trả của order** = tổng `transactions` có `order_id` đó.
- **Future Wallet** = tổng True Cost của order đang mở − đã trả.
- **True Cost** = giá goods + ship + thuế + phụ phí − giảm giá. Nếu có thành phần chưa biết, hiển thị "ít nhất X", không coi là 0.

## 5. Database sơ bộ

| Bảng | Cột chính |
|---|---|
| `profiles` | user_id, nickname, avatar_path, bias, theme, locale, default_currency, timezone |
| `fandoms` | id, user_id, name, color |
| `categories` | id, user_id, name, kind (income/expense), icon |
| `shops` | id, user_id, name, url, platform, is_favorite |
| `transactions` | id, user_id, kind, amount, currency, fx_rate, base_currency, occurred_at, category_id, fandom_id, order_id?, note |
| `budgets` | id, user_id, month, fandom_id?, amount, currency |
| `orders` | id, user_id, shop_id, currency, shipping_fee?, tax?, extra_fee?, discount?, payment_status, shipping_status, payment_deadline?, eta?, tracking_code?, source_url?, note |
| `order_items` | id, order_id, item_id, version?, quantity, unit_price? |
| `items` | id, user_id, name, fandom_id, version?, status (wishlist/ordered/owned/looking_for), image_path?, target_price?, note |
| `attachments` | id, user_id, order_id?, transaction_id?, path, kind |
| `events` | id, user_id, title, type, starts_at, timezone, note (chỉ sự kiện tự tạo) |

Cột có `?` là nullable. Ngày của order không chép sang `events`: Calendar đọc từ một view gộp `events` và `orders`, nên không bao giờ lệch.

**Phase 4:** `imports`, `offers`, `releases`, `notifications`, `ai_usage`.
**Phase 5:** `merch_archive` (dữ liệu dùng chung, chỉ đọc với người dùng), `merch_embeddings` (pgvector).

**Quy tắc:** tiền là `numeric(14,2)`, tỷ giá `numeric(18,8)`; RLS `user_id = auth.uid()` trên mọi bảng cá nhân; `order_items` kiểm tra quyền qua `orders`; Storage bucket private theo thư mục `user_id`.

## 6. Chi phí

Kiểm tra ngày 2026-12-30. Xem lại trước Phase 2.

| Dịch vụ | Gói miễn phí | Giới hạn cần chú ý |
|---|---|---|
| Supabase Free | 500 MB database, 1 GB storage, 5 GB egress, 50.000 MAU | Project bị pause sau 1 tuần không hoạt động; không có backup; tối đa 2 project active |
| Vercel Hobby | $0 | Chỉ dùng cá nhân, phi thương mại; cron tối đa 1 lần/ngày |
| AI API | Trả theo lượt dùng | Chưa ước tính; chọn provider và đo thử ở đầu Phase 4 |

Supabase Pro từ $25/tháng khi cần backup hằng ngày và không bị pause.

- Storage 1 GB là giới hạn chạm sớm nhất: nén ảnh ở client trước khi upload.
- MVP có thể chạy với $0/tháng trong các giới hạn trên.
- Kiểm soát AI: hạn mức mỗi user mỗi ngày, cache theo hash input, resize ảnh, ghi `ai_usage`, có công tắc tắt AI.

## 7. AI feasibility

| Tính năng | Khả thi | Ghi chú |
|---|---|---|
| Smart Import: văn bản, screenshot | Cao | Structured JSON, người dùng xác nhận trước khi lưu |
| Smart Import: URL | Trung bình | Nhiều trang chặn hoặc cần đăng nhập; luôn có đường dán văn bản hoặc ảnh |
| Merch Compare | Trung bình | So sánh các offer người dùng đã nhập, không tự quét shop |
| Release Radar | Cao | Dữ liệu từ người dùng nhập hoặc Smart Import |
| Merch Lens | Thấp lúc đầu | Chất lượng phụ thuộc hoàn toàn vào độ lớn của Merch Archive |

## 8. Rủi ro

| Rủi ro | Mức | Cách xử lý |
|---|---|---|
| Merch Lens không có đủ dữ liệu hợp lệ | Cao | Chốt nguồn dữ liệu trước Phase 5; nếu không có, giới hạn tìm trong collection của người dùng |
| Không đọc được bài Facebook | Cao | Không scrape; dùng screenshot hoặc văn bản |
| Scope lớn cho một developer | Cao | Khóa MVP ở mục 1, duyệt từng phase |
| Primary của cả 6 themes không đủ contrast với chữ trắng | Trung bình | Xem bảng dưới; xử lý ở Phase 1 |
| Cron 1 lần/ngày không đủ cho nhắc deadline theo giờ | Trung bình | Phase 4: gộp nhắc theo ngày, hoặc dùng scheduler khác |
| AI trích xuất sai giá hoặc deadline | Trung bình | Hiển thị độ tin cậy từng trường, bắt buộc xác nhận |
| Mất dữ liệu trên Supabase Free | Trung bình | Export định kỳ; nâng Pro trước khi có người dùng thật |

**Contrast của Primary với chữ trắng** (WCAG AA cần 4.5 cho chữ thường):

| Strawberry | Lavender | Matcha | Blueberry | Peach | Vanilla |
|---|---|---|---|---|---|
| 3.76 | 3.76 | 3.55 | 2.93 | 2.69 | 3.23 |

Đề xuất: giữ nguyên bảng màu, thêm token `primary-strong` đậm hơn cho nút và link, dùng chữ tối trên Accent.

## 9. Quyết định cần chốt

| # | Câu hỏi | Đề xuất |
|---|---|---|
| D1 | FanOS dùng cá nhân hay mở cho người khác? Có kế hoạch thu phí? | Cá nhân/beta nhỏ, phi thương mại, để dùng gói miễn phí |
| D2 | Tỷ giá lấy từ đâu? | MVP: nhập tay, gợi ý tỷ giá lần trước; API để sau |
| D3 | Đăng nhập bằng gì? | Email + Google |
| D4 | Mascot: thỏ, mèo hay gấu? | Thỏ |
| D5 | Đồng ý bảng MVP ở mục 1? | Có |
