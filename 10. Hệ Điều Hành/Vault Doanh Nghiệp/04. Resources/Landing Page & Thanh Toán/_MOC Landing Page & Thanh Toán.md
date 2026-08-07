---
tags: [moc, landing-page]
created: 2026-08-07
---

# _MOC Landing Page & Thanh Toán

Tài liệu kỹ thuật cho nhóm 14 skill dựng landing page. Quy trình chạy và quy ước nằm ở **mục 8 trong `CLAUDE.md`** — file này chỉ chứa sơ đồ thuật toán chi tiết.

## Ba sơ đồ thuật toán

| Tài liệu | Nội dung | Đọc khi |
|---|---|---|
| [[Sơ Đồ Thuật Toán — Landing Page & Supabase]] | Luồng đầy đủ: form → tính đơn → sinh VietQR → webhook Sepay → đánh dấu đã trả → gửi email + Telegram. Vòng đời `status`: `pending` 7 ngày → `paid` 90 ngày → `expired` tự dọn bằng pg_cron | **Bắt buộc đọc** trước khi sửa bất cứ thứ gì chạm tới đơn hàng hoặc webhook |
| [[Sơ Đồ Thuật Toán — Hệ Thống Affiliate]] | Gán đơn theo last-touch cookie 30 ngày, tính hoa hồng theo bậc, vòng đời chi trả (chờ duyệt → đã duyệt → đã trả) | Trước khi chạy `/biz-affiliate-system` |
| [[Sơ Đồ Thuật Toán — Cấp License Sản Phẩm Số (ví dụ Revit)]] | Ví dụ đầy đủ một hệ thống cấp và kiểm tra mã bản quyền cho phần mềm bán ra | Khi bán sản phẩm số cần khoá bản quyền — đây là **ví dụ tham khảo**, không phải chuẩn bắt buộc |

## Chạy pipeline

Xem `CLAUDE.md` mục 8. Tóm tắt thứ tự:

`/market-research` → `/biz-offer-alex-hormozi` → `/ui-ux-pro-max` → `/biz-setup-sepay-payment` → `/biz-email-setup` → `/biz-telegram-payment-notify` → `/biz-nextjs-chatbot-openrouter` → `/biz-deploy-vercel` → `/biz-admin-leads-dashboard`

Nâng cấp tuỳ chọn sau đó: `/biz-affiliate-system` · `/biz-admin-google-auth` · `/biz-i18n-landing-page`

## Hai điều dễ quên nhất

1. **Đọc `Brand Voice — Giọng Thương Hiệu.md` trước khi chạy `/ui-ux-pro-max`.** Không đọc thì trang ra đúng kỹ thuật nhưng sai thương hiệu — màu, font, giọng chữ đều là mặc định của skill.
2. **Ghi kết quả ngược vào vault sau khi trang lên sóng.** Offer đã chốt về `00. Business Context/Sản Phẩm & Dịch Vụ/`, quyết định giá về `Decisions/`, URL về `03. Areas/Marketing Channels/`. Bảng đầy đủ ở `CLAUDE.md` mục 8b.

## 🔗 Kết nối với

- [[_MOC 00. Business Context]] — nguồn ngữ cảnh mà pipeline phải đọc trước
- [[Business Model Canvas — Rocket Agent]] — offer bán trên landing page phải khớp giá trị cốt lõi ở đây
- [[Hồ Sơ Mô Hình Kinh Doanh]]
