---
tags: [moc, ban-do]
type: moc
cap-nhat: 2026-08-07
---

# 🗺️ MOC Tổng — Bản Đồ Vault

> Cửa vào duy nhất. Bắt đầu ở đây khi không biết bắt đầu ở đâu.

**Mới dùng vault lần đầu?** → [[Hướng Dẫn Toàn Tập — Dành Cho Học Viên]]
**Muốn hiểu vì sao kiến trúc như vậy?** → [[Vault SME — Hướng Dẫn]]
**Luật bắt buộc khi làm việc trong vault?** → [[CLAUDE]]

---

## 🏛️ Lớp 1 — Ngữ cảnh doanh nghiệp

> **Nguồn sự thật duy nhất.** Mọi skill đọc ngược về đây trước khi làm bất cứ gì.

| File | Nội dung | Trạng thái |
|---|---|---|
| [[Hồ Sơ Mô Hình Kinh Doanh]] | **6 tham số điều khiển toàn hệ thống** | ⚠️ điền tạm |
| [[Chân Dung Doanh Nghiệp]] | Bán gì, cho ai, khác đối thủ chỗ nào | ⚠️ điền tạm |
| [[Brand Voice — Giọng Thương Hiệu]] | Xưng hô, giọng, từ nên/tránh | ⚠️ điền tạm |
| [[Định Vị Thương Hiệu]] | Câu định vị, bối cảnh cạnh tranh | ⚠️ điền tạm |
| [[AI-Sale-Assistant]] | AI được và không được tự làm gì | ⚠️ chờ phê duyệt |
| [[Business Model Canvas — Rocket Agent]] | 9 ô mô hình kinh doanh | ⚠️ dựng bởi AI |
| [[Đánh Giá Mô Hình Kinh Doanh — Rocket Agent]] | Mâu thuẫn và rủi ro | ☑ 5,5/10 |
| [[_MHKD Rocket Agent — Tổng Quan]] | 3 phân khúc + 4 giá trị cốt lõi | ⚠️ persona giả định |
| [[_MOC Sản Phẩm & Dịch Vụ]] | 6 gói, giá, hạn mức | ⚠️ **giá chưa chốt** |
| [[[Mẫu] Chân Dung CEO]] | Thương hiệu cá nhân founder | ☐ mẫu trống |

→ Cửa vào chi tiết: [[_MOC 00. Business Context]]

## 📥 Lớp 2 — PARA

| Thư mục | Là gì | Cửa vào |
|---|---|---|
| `01. Inbox/` | Bãi đáp tạm, cuối ngày dọn về 0 | [[_MOC 01. Inbox]] |
| `02. Projects/` | Có deadline cụ thể | [[_MOC 02. Projects]] |
| `03. Areas/` | Trách nhiệm liên tục | [[_MOC 03. Areas]] |
| `04. Resources/` | Tham khảo, tái sử dụng | [[_MOC 04. Resources]] |
| `05. Archive/` | Đã đóng, không xoá | [[_MOC 05. Archive]] |

### Năm Area

| Area | Nhịp | Cửa vào |
|---|---|---|
| Sales Pipeline & CRM | Hằng ngày | [[_MOC Sales Pipeline & CRM]] |
| Marketing Channels | Hằng tuần | [[_MOC Marketing Channels]] |
| Brand & Content | Hằng tuần | [[_MOC Brand & Content]] |
| Customer Success & Retention | Hằng tuần | [[_MOC Customer Success & Retention]] |
| Analytics & Reporting | **Hai tuần** | [[_MOC Analytics & Reporting]] |

### Sáu nhánh Resources

[[_MOC Playbooks]] · [[_MOC Templates]] · [[_MOC Frameworks]] · [[_MOC Market & Competitor Research]] · [[_MOC Knowledge]] · [[_MOC Landing Page & Thanh Toán]] · [[Thư Viện Lời Khách]]

## 👤 Lớp 3 — Thực thể

| Thư mục | Ghi gì | Bắt buộc link tới |
|---|---|---|
| `People/` | 1 file/người | Phân khúc + công ty |
| `Companies/` | 1 file/công ty | Người liên hệ |
| `Meetings/` | Biên bản mỗi cuộc gặp | **`People/` + `Companies/` + dự án** |
| `Decisions/` | Quyết định giá, kênh, ngân sách | Lý do + dữ liệu |
| `Daily/` | Nhật ký công việc 3–5 dòng | Việc hôm đó |
| `Nhật Ký CEO/` | Nhật ký cá nhân founder | [[_MOC Nhật Ký CEO]] |

## 💻 output/ — mã nguồn, không phải note

Đã chặn khỏi Obsidian và khỏi git. **Không chạy `npm install` ở gốc vault.**
Tài liệu kỹ thuật: [[_MOC Landing Page & Thanh Toán]]

---

## ⚡ Ba việc cần làm sớm nhất

Rút ra từ trạng thái hiện tại của vault:

| # | Việc | Vì sao gấp | Làm bằng |
|---|---|---|---|
| 1 | **Chủ doanh nghiệp xác nhận 6 tham số**, đặc biệt `chu-ky-ban-ngay: 45` | Nó điều khiển mọi ngưỡng thời gian. Sai nó là sai hàng chục khuyến nghị | Đọc [[Hồ Sơ Mô Hình Kinh Doanh]] |
| 2 | **Chốt giá 6 gói** rồi ghi vào `Decisions/` | Chưa chốt thì không báo giá khách được | [[_MOC Sản Phẩm & Dịch Vụ]] |
| 3 | **Chốt phí vượt hạn mức** cho mọi gói | Không có nó thì hợp đồng đầu tiên đã đặt bẫy biên lợi nhuận | [[_MOC Sản Phẩm & Dịch Vụ]] |

## 🚦 Ba con số chưa có mà cả hệ thống đang đứng lên

| Giả định | Đang dùng | Cần đo |
|---|---|---|
| Chu kỳ bán | **45 ngày** ⚠️ | Sau 5–10 khách đầu |
| Giữ khách | **24–30 tháng** ⚠️ | Từ tháng thứ 6 |
| Thị trường chấp nhận giá 3,9–29 triệu đ/tháng | ⚠️ chưa kiểm chứng | Sau 5 buổi soi quy trình |

---

## 🧭 Đang ở bước nào — Khung 12 bước

| Bước | Trạng thái ước lượng |
|:--:|---|
| 01 Nền Móng | ⚠️ Chưa rõ ai chốt cuối về giá/ngân sách |
| 02 Định Vị | ☑ Có câu định vị — chưa kiểm chứng bằng khách thật |
| 03 Nghiên Cứu | ⚠️ Có số liệu thị trường, **chưa có file đối thủ nào** |
| 04 Offer & Giá | ⚠️ Có bảng giá đề xuất, **chưa chốt, chưa biết điểm hoà vốn** |
| 05 Phễu | ☐ Chưa dựng |
| 06 Nội Dung | ☐ Chưa có trụ cột, chưa có lịch |
| 07 Quảng Cáo | 🔒 Chưa bật — đúng theo kế hoạch |
| 08 Bán Hàng | ☐ Chưa có kịch bản nào |
| 09 Giao Hàng | ☐ Chưa có SOP onboarding |
| 10 Giữ Khách | ☐ Chưa có khách để giữ |
| 11 Đo Lường | ☐ Chưa cài tracking, chưa có dữ liệu thật |
| 12 Cải Tiến | — |

> Chấm điểm chính xác: `/chan-doan-nhanh` · Kiểm tra bằng bằng chứng: `/kiem-tra-cong tất cả`

## 🔗 Kết nối với

- [[Hướng Dẫn Toàn Tập — Dành Cho Học Viên]] — hướng dẫn đầy đủ cho học viên
- [[Vault SME — Hướng Dẫn]] — lý do kiến trúc
- [[CLAUDE]] — luật bắt buộc
- [[_MOC Frameworks]] — bảng tra 12 bước
