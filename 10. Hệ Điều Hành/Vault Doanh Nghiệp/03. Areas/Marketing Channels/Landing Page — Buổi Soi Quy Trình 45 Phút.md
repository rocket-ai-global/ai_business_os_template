---
tags: [marketing, kenh, landing-page]
type: ho-so-kenh
trang-thai: da-dung-chua-len-song
phan-khuc: PK1
cap-nhat: 2026-08-07
---

# Landing Page — Buổi Soi Quy Trình 45 Phút

> [!info] Trạng thái: **đã dựng xong, chưa lên sóng**
> Mã nguồn nằm ở `output/rocket-agent-soi-quy-trinh/landing-page/`. Chạy được, `npm run build` đã qua. Chưa deploy nên **chưa có URL**.

---

## 1. Trang này làm gì

| | |
|---|---|
| Phân khúc | [[PK1 — SME Có Đội Bán Hàng & CSKH]] |
| Giá trị bán | [[GT1 — Nhân Sự Số Trực 24-7]] |
| Mục tiêu chuyển đổi | **Một mục tiêu duy nhất:** đăng ký buổi soi quy trình 45 phút miễn phí |
| Không có trên trang | Giá gói, nút thanh toán, đặt lịch tự động |
| Form | Ba trường — họ tên, số điện thoại, email — cộng một ô tích đồng ý dữ liệu |
| Ngưỡng cam kết trên trang | Gọi lại **trong 4 giờ làm việc** (tính từ `chu-ky-ban-ngay: 45` trong [[Hồ Sơ Mô Hình Kinh Doanh]]) |

Trang là cửa cuối của mọi kênh khác. Theo [[_MOC Marketing Channels]], kênh 1–4 đều dẫn về đây, và chỉ số dẫn dắt của toàn bộ tăng trưởng là **số buổi soi/tháng × tỷ lệ chốt từ buổi soi**.

## 2. Vì sao không bán gói trên trang này

Ba lý do, xếp theo mức ràng buộc:

1. **Giá chưa được chốt.** [[_MOC Sản Phẩm & Dịch Vụ]] ghi rõ toàn bộ giá hiện tại là đề xuất của AI, chưa dùng để báo khách. Đưa giá chưa chốt lên trang công khai là tự khoá mình vào một con số.
2. **Chu kỳ bán 45 ngày.** PK1 không mua qua một trang web. Đường đi thật là: thấy nội dung → buổi soi → đề xuất → im lặng 2–3 tuần → ký. Trang chỉ cần đưa khách sang bước hai.
3. **Chưa có bằng chứng.** Không có case study thì trang bán gói sẽ phải bù bằng chữ, và chữ không thay được số.

## 3. Cấu trúc trang

| # | Khối | Nội dung chính |
|---|---|---|
| 1 | Màn đầu | Tiêu đề + form ngay bên phải, không cần cuộn |
| 2 | Vấn đề | Ba chỗ tiền rơi: ngoài giờ · nhân viên nghỉ mang tệp khách · lương tăng nhanh hơn doanh số |
| 3 | Trong buổi có gì | 45 phút chia bốn việc, ghi rõ số phút từng phần |
| 4 | Khách cầm về | Bảng đo đường cơ sở · danh sách câu hỏi lặp · bản đồ khâu phụ thuộc người |
| 5 | So sánh | Chatbot kịch bản / nhân sự số / thuê thêm người — **cột Rocket Agent để trống ô giá** |
| 6 | Bằng chứng | **Đang ẩn** — tự hiện khi điền dữ liệu thật |
| 7 | Câu hỏi thường gặp | 7 phản đối lấy từ [[PK1 — SME Có Đội Bán Hàng & CSKH]] mục 12 |
| 8 | Đăng ký lần hai | Form lặp lại trên nền tối |

## 4. Bốn chỗ đang trống — không phải lỗi

| Chỗ trống | Vì sao | Gỡ bằng cách nào |
|---|---|---|
| Khối bằng chứng | [[Chân Dung Doanh Nghiệp]] mục 7: chưa có bằng chứng nào ở trạng thái "đã có" | Gom case study + ảnh hội thoại, lưu vào `04. Resources/Feedback & Chứng Thực/`, rồi điền `lib/proof.ts` |
| Thông tin liên hệ ở chân trang | Vault chưa có hotline, email, Zalo OA, mã số thuế | Điền `lib/site.ts` và cập nhật [[Chân Dung Doanh Nghiệp]] mục 2 |
| Nơi lưu lead | Chưa nối kho dữ liệu — lead hiện chỉ nằm trong log server | Chạy `/biz-setup-sepay-payment` hoặc đặt biến `LEAD_WEBHOOK_URL` |
| Giá | Chưa chốt | Chủ doanh nghiệp chốt, ghi vào `Decisions/`, rồi mới cân nhắc thêm khối giá |

Danh sách đầy đủ nằm ở `output/rocket-agent-soi-quy-trinh/landing-page/CHUA-DIEN.md`.

> [!danger] Chưa đưa quảng cáo vào trang này
> Chưa nối nơi lưu lead thì mọi đăng ký chạy vào trang sẽ mất. Và theo [[_MOC Marketing Channels]], quảng cáo trả phí chỉ bật sau khi biết tỷ lệ chốt từ buổi soi.

## 5. Số cần đo khi trang lên sóng

Ghi vào `03. Areas/Analytics & Reporting/`, nhịp **hai tuần một lần** theo [[Hồ Sơ Mô Hình Kinh Doanh]]:

- Lượt vào trang, chia theo kênh dẫn về
- Tỷ lệ điền form trên tổng lượt vào
- Số buổi soi thật sự diễn ra trên số đăng ký (tỷ lệ đến hẹn)
- **Tỷ lệ chốt từ buổi soi** — chỉ số dẫn dắt của toàn bộ tăng trưởng
- Chu kỳ bán thực tế, để xác nhận hay bác bỏ giả định 45 ngày

Lead chảy vào [[_MOC Sales Pipeline & CRM]].

## 6. Việc tiếp theo, theo thứ tự

1. Chủ doanh nghiệp đọc lại toàn bộ chữ trên trang — giọng và cam kết 4 giờ
2. Điền thông tin liên hệ thật (`lib/site.ts`)
3. Nối nơi lưu lead — `/biz-setup-sepay-payment`
4. Email xác nhận tự động — `/biz-email-setup`
5. Đưa lên sóng — `/biz-deploy-vercel`, xong quay lại ghi URL và ngày lên vào file này
6. Gom bằng chứng dần — `/testimonial-collector`

## 🔗 Kết nối với

- [[_MOC Marketing Channels]] — trang này là kênh số 5 trong bảng ưu tiên
- [[PK1 — SME Có Đội Bán Hàng & CSKH]] — nguồn của nỗi đau, phản đối và persona
- [[GT1 — Nhân Sự Số Trực 24-7]] — giá trị bán
- [[Brand Voice — Giọng Thương Hiệu]] — giọng chữ trên trang
- [[Chân Dung Doanh Nghiệp]] — mục 7 giải thích vì sao khối bằng chứng trống
- [[_MOC Sản Phẩm & Dịch Vụ]] — vì sao chưa đưa giá lên trang
- [[_MOC Sales Pipeline & CRM]] — nơi lead từ trang chảy vào
