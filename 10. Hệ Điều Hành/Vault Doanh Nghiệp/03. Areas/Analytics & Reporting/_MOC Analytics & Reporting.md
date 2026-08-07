---
tags: [moc, analytics]
type: moc
---

# _MOC Analytics & Reporting

> Đọc số, tìm nguyên nhân, viết báo cáo. **Nhịp: hai tuần một lần.**

---

## Nhịp đọc số — vì sao là hai tuần

Tính từ `chu-ky-ban-ngay: 45` trong [[Hồ Sơ Mô Hình Kinh Doanh]]:

> < 30 ngày → tuần · **30–90 ngày → hai tuần** · > 90 ngày → tháng

Đọc dày hơn nhịp này với chu kỳ bán 45 ngày là **đọc nhiễu**, không phải đọc số: chưa đủ giao dịch để một tuần nói lên điều gì.

⚠️ Chu kỳ 45 ngày đang là **giả định**. Đo lại sau 5–10 khách rồi nhịp này tự đổi theo.

## Thư mục con

| Thư mục | Ghi gì | Nhịp |
|---|---|---|
| `Báo Cáo Ngày/` | Số thô: lead vào, tin nhắn, đơn | Hằng ngày (tự động nếu được) |
| `Báo Cáo Tuần/` | Tổng hợp tuần — dùng cho họp tuần | Hằng tuần |
| `Báo Cáo Quý/` | Rà quý, so mục tiêu, quyết định lớn | Hằng quý |
| `Chăm Sóc Khách Hàng/` | Phễu chat, tốc độ phản hồi | Hằng tuần |
| `Tương Tác Mạng Xã Hội/` | Follower, reach, engagement từng kênh | Hằng tuần |

## Sáu chỉ số quan trọng nhất

Lấy từ [[PK1 — SME Có Đội Bán Hàng & CSKH]] mục 15:

| # | Chỉ số | Vì sao đo |
|---|---|---|
| 1 | **Số buổi soi quy trình/tháng × tỷ lệ chốt từ buổi soi** | Chỉ số dẫn dắt của toàn bộ tăng trưởng |
| 2 | **Chu kỳ bán thực tế (ngày)** | Đang giả định 45 — điều khiển mọi ngưỡng của hệ thống |
| 3 | **Tỷ lệ giữ khách sau tháng 6 và tháng 12** | Giả định rủi ro nhất của mô hình |
| 4 | **Doanh thu đều đặn / tổng doanh thu** | Mục tiêu vượt 60% từ năm 2. Dưới mức đó là xưởng gia công, không phải công ty sản phẩm |
| 5 | Doanh thu trung bình/khách/tháng | Đo đường bán thêm có chạy không |
| 6 | **Tỷ lệ hội thoại agent xử lý trọn không cần người** | Đo chất lượng sản phẩm — cũng là chỉ số khách quan tâm nhất. Mục tiêu 60–80%; **dưới 50% là khách sẽ không thấy đáng tiền** |

## Nguyên tắc đọc số

1. **Đo đường cơ sở trước.** Không có "trước" thì "sau" vô nghĩa.
2. **Tách fact / suy luận / giả định** trong mọi phân tích.
3. **Không bịa số.** Chưa có dữ liệu thì ghi "chưa có dữ liệu".
4. **Biết tăng giảm chưa đủ — phải giải thích được vì sao.** Đây là cổng Xong của Bước 11.

## Skill dùng ở Area này

```
/marketing-measurement-designer   ← thiết kế hệ đo TRƯỚC khi phân tích
/do-luong-tracking                ← cài GA4, GTM
/kpi-dashboard                    ← dựng dashboard
        ↓ (mỗi kỳ đọc số)
/marketing-performance-analysis   ← phân tích
/marketing-root-cause             ← khi số xấu mà không hiểu vì sao
/marketing-report-writer          ← viết báo cáo
/chuan-bi-hop-tuan                ← sinh nghị trình họp từ số thật trong vault
```

## Trạng thái hiện tại

| Việc | Trạng thái |
|---|---|
| Hệ đo lường thiết kế xong | ☐ chưa có |
| GA4 / GTM đã cài | ☐ chưa |
| Dashboard chỉ số | ☐ chưa có |
| Dữ liệu vận hành thật | ☐ **chưa có khách nào** — mọi con số hiện tại đều là giả định |

## 🔗 Kết nối với

- [[_MOC 03. Areas]]
- [[Hồ Sơ Mô Hình Kinh Doanh]] — nguồn của nhịp đọc số
- [[_MOC Sales Pipeline & CRM]] · [[_MOC Marketing Channels]]
- [[PK1 — SME Có Đội Bán Hàng & CSKH]] mục 15 — bộ KPI
- [[GT1 — Nhân Sự Số Trực 24-7]] mục 12 — KPI giá trị cảm nhận
