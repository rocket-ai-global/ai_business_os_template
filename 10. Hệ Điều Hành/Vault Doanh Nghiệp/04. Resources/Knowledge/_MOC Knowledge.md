---
tags: [moc, knowledge]
type: moc
---

# _MOC Knowledge

> Kiến thức nền cần tra lại: luật, quy định, đối tác hạ tầng, thuật ngữ.

---

## Pháp lý — thứ phải nắm

| Văn bản | Hiệu lực | Ảnh hưởng gì tới Rocket Agent |
|---|---|---|
| **Luật Bảo vệ dữ liệu cá nhân 2025** | **01/01/2026** | Hết thời "đồng ý ngầm" và "điều khoản mẫu". Mọi agent chạy trên dữ liệu khách phải có đồng ý rõ ràng, nhật ký truy vết, hợp đồng xử lý dữ liệu |
| **Nghị định 356/2025** | **01/01/2026** | Hướng dẫn thi hành luật trên |
| **Quyết định 433/QĐ-TTg** (16/3/2026) | Đang hiệu lực | Đề án hỗ trợ 500.000 SME chuyển đổi số, ≥300.000 SME ứng dụng AI đến 2030. **Cửa vào chương trình này đáng giá hơn nhiều tháng chạy quảng cáo** |

Chi tiết áp dụng: [[GT4 — Triển Khai AI Đúng Luật Dữ Liệu]] · Ranh giới vận hành: [[AI-Sale-Assistant]] mục 5.

Rà rủi ro tuân thủ theo ngành: `/tuan-thu-nganh-vn`.

## Đối tác hạ tầng

| Loại | Đơn vị | Mất thì sao |
|---|---|---|
| **Nền tảng kênh** | Zalo OA (đối tác ZNS), Meta, TikTok Shop, tổng đài (Stringee, Omicall) | 🔴 **Mất quyền truy cập Zalo OA là mất sản phẩm chính** |
| Nhà cung cấp mô hình AI | Anthropic, OpenAI, Google | 🟠 Thay được nhưng tốn công hiệu chỉnh lại |
| Đám mây trong nước | Viettel IDC, VNG Cloud, FPT | 🟡 Nhiều lựa chọn |
| Phần mềm nghiệp vụ Việt | MISA, KiotViet, Sapo, Haravan, Nhanh.vn | 🟠 Chậm tăng trưởng, không sập |

## Hạ tầng cho pipeline landing page

Xem [[_MOC Landing Page & Thanh Toán]]: Supabase (lưu lead/đơn) · Sepay (VietQR + webhook) · Vercel (chạy trang) · OpenRouter (chatbot) · SMTP (email).

## Thuật ngữ giữ nguyên tiếng Anh

Theo mục 0 của [[CLAUDE]]: `SEO` `ROAS` `CPM` `CTR` `CTA` `landing page` `email` `webinar` `pipeline`.

**Thuật ngữ nội bộ nên thống nhất:**

| Từ | Nghĩa trong vault này |
|---|---|
| **Buổi soi quy trình** | Buổi tư vấn 45 phút miễn phí — vũ khí bán hàng chính, **không phải demo** |
| **Đường cơ sở** | Số đo 2 tuần trước khi bật agent, để chứng minh cải thiện |
| **Chuyển giao** | Agent chuyển hội thoại cho người thật |
| **Kho tri thức** | Tập thông tin đã duyệt mà agent được phép trả lời trong đó |
| **Hạn mức** | Số hội thoại/tháng trong gói. Vượt thì tính phí vượt |
| **Nhân sự số** | Cách gọi agent khi nói với khách — **không nói "AI", "chatbot", "bot"** |

## 🔗 Kết nối với

- [[_MOC 04. Resources]]
- [[GT4 — Triển Khai AI Đúng Luật Dữ Liệu]]
- [[AI-Sale-Assistant]]
- [[Brand Voice — Giọng Thương Hiệu]] — từ nên/tránh
- [[_MOC Landing Page & Thanh Toán]]
