# _MOC 00. Business Context

Nguồn sự thật duy nhất về doanh nghiệp. **Mọi skill đọc ngược về đây.** Chưa điền xong thư mục này thì mọi kết quả AI tạo ra đều chung chung.

## Cần có gì — và tạo bằng cách nào

| File | Bắt buộc | Tạo bằng | Trạng thái |
|---|:--:|---|---|
| [[Hồ Sơ Mô Hình Kinh Doanh]] | ⭐⭐⭐ | `/mo-hinh-kinh-doanh` (giai đoạn cuối) | ⚠️ điền tạm bởi AI, chờ xác nhận |
| [[Chân Dung Doanh Nghiệp]] | ⭐⭐⭐ | `/mo-hinh-kinh-doanh` | ⚠️ **điền tạm** — cô đọng từ canvas, 7 mục còn ❓ chờ chủ DN |
| [[Brand Voice — Giọng Thương Hiệu]] | ⭐⭐⭐ | `/brand-voice-guide` | ⚠️ **điền tạm** — 4 thuộc tính giọng là suy luận của AI |
| [[Business Model Canvas — Rocket Agent]] + [[Business Model Canvas.canvas\|.canvas]] | ⭐⭐ | `/mo-hinh-kinh-doanh` | ⚠️ dựng bởi AI, chờ xác nhận |
| `MHKD/Phân Khúc Khách Hàng/PK*.md` — 3 phân khúc | ⭐⭐⭐ | `/mo-hinh-kinh-doanh` · `/customer-persona` | ⚠️ persona còn là giả định |
| `MHKD/Giá Trị Cốt Lõi/GT*.md` — 4 giá trị | ⭐⭐ | `/mo-hinh-kinh-doanh` | ⚠️ giá còn là đề xuất |
| [[Đánh Giá Mô Hình Kinh Doanh — Rocket Agent]] | ⭐⭐ | `/mo-hinh-kinh-doanh` | ☑ — điểm 5,5/10, có 5 việc cần sửa ngay |
| [[_MOC Sản Phẩm & Dịch Vụ]] — 6 gói | ⭐⭐⭐ | `/thiet-ke-offer` · `/pricing-strategy` | ⚠️ **giá đề xuất, chưa chốt** — không dùng báo khách |
| [[Định Vị Thương Hiệu]] | ⭐⭐ | `/brand-positioning-builder` | ⚠️ **điền tạm** |
| [[[Mẫu] Chân Dung CEO]] → `Chân Dung CEO — [Tên].md` | ⭐ | `/hoan-tat-business-context` | ☐ **mẫu trống** — chưa có tên founder |
| [[AI-Sale-Assistant]] | ⭐ | `/hoan-tat-business-context` | ⚠️ **chờ phê duyệt** — bảng phân quyền chưa được chốt |

⭐⭐⭐ không có thì hệ thống không chạy được · ⭐⭐ nên có · ⭐ có thì tốt

> [!warning] Mọi file trong thư mục này đang ở trạng thái `da-dien-tam`
> Chưa có file nào được chủ doanh nghiệp xác nhận. AI dựng chúng từ nghiên cứu thị trường (có nguồn thật) cộng suy luận (không có nguồn).
>
> **Ba con số cả hệ thống đang đứng lên mà chưa ai đo:**
> 1. Chu kỳ bán **45 ngày** — điều khiển mọi ngưỡng thời gian
> 2. Giữ khách **24–30 tháng** — LTV/CAC đẹp trên giấy đứng hoàn toàn trên số này
> 3. Thị trường chấp nhận giá **3,9–29 triệu đ/tháng** — khi mặt bằng chatbot là 2–5 triệu

## Sáu gói sản phẩm

| Gói | Triển khai | Thuê bao/tháng | Phân khúc |
|---|---|---|---|
| [[Gói Khởi Động]] | 15.000.000 đ | 3.900.000 đ | PK1 |
| [[Gói Tăng Trưởng]] | 35.000.000 đ | **9.900.000 đ** ← gói chủ lực | PK1 |
| [[Gói Vận Hành]] | 80.000.000 đ | 29.000.000 đ | PK1, PK3 |
| [[Gói Bệ Phóng Cá Nhân]] | 0 đ | 490.000 – 2.900.000 đ | PK2 |
| [[Đào Tạo AI Cho Doanh Nghiệp]] | 15–50 triệu đ/buổi | — | PK1, PK3 |
| [[Dự Án Số Hoá Theo Yêu Cầu]] | 100 triệu – 1 tỷ đ | Bảo trì 12–18%/năm | PK3 |

🔴 **Chưa gói nào có phí vượt hạn mức.** Bán hợp đồng đầu tiên khi chưa có nó là tự đặt bẫy biên lợi nhuận.

## Làm theo thứ tự này

```
1. /mo-hinh-kinh-doanh          → 9 ô canvas + 6 tham số điều khiển + PK/GT   ☑ đã xong
2. /hoan-tat-business-context   → quét xem còn thiếu gì, hỏi để điền nốt      ← ĐANG CẦN
3. /brand-voice-guide           → chốt giọng thương hiệu bằng phỏng vấn       ← ĐANG CẦN
4. /pricing-strategy            → chốt giá 6 gói + phí vượt hạn mức           ← GẤP
5. /kiem-tra-cong 02            → chấm cổng, xem đã qua chưa
```

## Ba nguyên tắc

1. **Vault này chỉ cho một công ty.** Nhiều dòng sản phẩm thì mỗi thứ một file, không tạo thư mục công ty con.
2. **Không bịa.** Chưa biết thì để trống và đánh dấu, đừng điền cho đủ.
3. **Đổi ở đây kéo theo đổi hàng chục chỗ khác.** Mỗi lần sửa, ghi lý do vào `Decisions/`.

## 🔗 Kết nối với

- [[MOC Tổng — Bản Đồ Vault]] — cửa vào toàn vault
- [[Hướng Dẫn Toàn Tập — Dành Cho Học Viên]] — Phần 3.1
- [[CLAUDE]] — luật bắt buộc
