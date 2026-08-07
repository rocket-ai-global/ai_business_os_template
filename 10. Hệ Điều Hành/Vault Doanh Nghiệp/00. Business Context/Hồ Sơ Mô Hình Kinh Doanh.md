---
type: business-context
trang-thai: da-dien-tam
cap-nhat: 2026-08-07
# --- 6 THAM SỐ ĐIỀU KHIỂN — mọi skill đọc từ đây ---
loai-san-pham: hon-hop        # dịch vụ triển khai + sản phẩm số thuê bao, mỗi loại > 25% doanh thu
chu-ky-ban-ngay: 45           # ⚠️ GIẢ ĐỊNH — lấy theo PK1, chưa đo thật
nguoi-mua-la-nguoi-dung: khong  # chủ DN trả tiền, nhân viên sale/CSKH mới là người dùng hằng ngày
mua-vu: deu                   # B2B, nhu cầu tương đối đều cả năm
thang-cao-diem:               # để trống vì mua-vu = deu
so-huu-diem-cham: co          # bán qua tư vấn, ký hợp đồng trực tiếp, giữ đủ dữ liệu khách
mo-hinh-mua-lai: lien-tuc     # thuê bao hằng tháng, khách ngừng được bất cứ lúc nào
chu-ky-tieu-dung-ngay:        # để trống vì mô hình mua lại = lien-tuc
---

# Hồ Sơ Mô Hình Kinh Doanh

> [!warning] Trạng thái: `da-dien-tam` — điền bởi AI, chưa được chủ doanh nghiệp xác nhận
> Sáu tham số trên do AI suy ra từ mô hình kinh doanh Rocket Agent (xem [[Business Model Canvas — Rocket Agent]]), **chưa có dữ liệu vận hành thật**. Tham số rủi ro nhất là `chu-ky-ban-ngay: 45` — nó điều khiển mọi ngưỡng thời gian của toàn hệ thống. Đo lại sau 5–10 khách đầu tiên rồi đổi `trang-thai` thành `da-dien`.

---

## Sáu tham số của Rocket Agent — vì sao chọn như vậy

| # | Tham số | Giá trị | Lý do |
|---|---|---|---|
| 1 | `loai-san-pham` | **`hon-hop`** | Doanh thu đến từ hai nguồn đều trên 25%: **dịch vụ** triển khai và số hoá quy trình (phí một lần 15–80 triệu đ, dự án 100 triệu – 1 tỷ đ), và **sản phẩm số** thuê bao hằng tháng. Hệ quả: cả Bước 08 (bán hàng) lẫn Bước 05–06 (phễu, nội dung) đều phải làm kỹ, không được lướt bước nào. |
| 2 | `chu-ky-ban-ngay` | **45** ⚠️ | Lấy theo [[PK1 — SME Có Đội Bán Hàng & CSKH]] — phân khúc chủ lực. PK2 chỉ 3–10 ngày, PK3 tới 90–150 ngày, nhưng tham số này phải theo phân khúc đóng góp doanh thu chính. Đường đi giả định: thấy nội dung → buổi soi quy trình → đề xuất → im lặng 2–3 tuần → ký. |
| 3 | `nguoi-mua-la-nguoi-dung` | **`khong`** | **Tham số quan trọng nhất bị bỏ sót nếu điền vội.** Chủ doanh nghiệp ký hợp đồng, nhưng trưởng nhóm sale và nhân viên CSKH mới là người phải dùng agent hằng ngày — và họ có lý do hợp lý để muốn nó thất bại (sợ bị thay thế). Hệ quả: `/customer-persona` chạy chế độ **hai lớp** và phải dựng phần **cầu nối** — nhân viên nói câu gì thì chủ quyết mua hoặc dừng. |
| 4 | `mua-vu` | **`deu`** | Nhu cầu tự động hoá không theo mùa. Có hai nhịp nhẹ cần biết nhưng **chưa đủ mạnh để bật `co-mua`**: chậm quanh Tết Nguyên đán (2–3 tuần), và nhích lên cuối năm khi doanh nghiệp duyệt ngân sách năm sau. Ghi vào lịch vận hành, đừng biến thành tham số. |
| 5 | `so-huu-diem-cham` | **`co`** | Giao dịch xảy ra trên kênh Rocket Agent kiểm soát: sale tư vấn, hợp đồng ký trực tiếp, thanh toán chuyển khoản. Sau khi bán, Rocket Agent có đủ tên, số điện thoại, email của khách. Hệ quả: dựng phễu cổ điển — nội dung → landing → thu thông tin → nuôi dưỡng → buổi soi quy trình → chốt. |
| 6 | `mo-hinh-mua-lai` | **`lien-tuc`** | Thuê bao hằng tháng, khách ngừng được bất cứ lúc nào, không có điểm tái quyết định cố định. Hệ quả: Bước 10 chạy `/churn-prevention-playbook` — chấm điểm sức khoẻ khách và can thiệp liên tục, **không** chạy chiến dịch dồn vào cửa sổ gia hạn. Chỉ báo rời bỏ sớm cần theo dõi: lượng hội thoại tụt, khách ngừng cập nhật kho tri thức, người phụ trách bên khách nghỉ việc. |

## Các ngưỡng hệ thống tự tính ra từ chu kỳ bán 45 ngày

| Việc | Công thức | **Ngưỡng của Rocket Agent** |
|---|---|---|
| Giữ lead tối đa trước khi trả về nhóm chung | 1,5 × chu kỳ bán | **68 ngày** |
| Thời hạn chạm lead nóng | 4 giờ nếu chu kỳ ≥ 30 ngày | **trong 4 giờ** |
| Nhắc lại sau khi gửi đề xuất | 5% · 15% · 30% chu kỳ bán | **ngày 2 · ngày 7 · ngày 14** |
| Nhịp đọc số | 30–90 ngày → hai tuần | **hai tuần một lần** |

> [!question] Một điểm nên cân nhắc lại
> Ngưỡng **chạm lead nóng trong 4 giờ** có thể mâu thuẫn với chính thông điệp bán hàng của Rocket Agent — công ty đang bán "trả lời trong 30 giây" mà lại để lead của mình chờ 4 tiếng.
>
> **Cách xử lý đúng là không sửa riêng ngưỡng này**, mà xem lại `chu-ky-ban-ngay`. Nếu thực tế đo được là dưới 30 ngày, hệ thống sẽ tự đổi sang ngưỡng 15 phút và mọi ngưỡng khác cũng dịch theo. Sửa lẻ từng ngưỡng sẽ làm hỏng tính nhất quán của toàn hệ thống.
>
> Ngoài ra, agent của chính Rocket Agent nên trả lời tự động ngay lập tức — 4 giờ là hạn cho **người** liên hệ lại, không phải hạn cho lần chạm đầu tiên.

## 🔗 Kết nối với

- [[Business Model Canvas — Rocket Agent]] — 9 ô mô hình kinh doanh
- [[_MHKD Rocket Agent — Tổng Quan]] — chi tiết từng phân khúc và giá trị cốt lõi
- [[Đánh Giá Mô Hình Kinh Doanh — Rocket Agent]] — mâu thuẫn và rủi ro cần sửa
- [[_MOC 00. Business Context]]

---

## Hướng dẫn gốc về sáu tham số

> [!important] File này điều khiển toàn bộ hệ thống
> Sáu tham số trong phần đầu file quyết định **mọi khuyến nghị** mà AI đưa ra sau này: giữ lead bao lâu, đọc số theo nhịp nào, chân dung khách mấy lớp, lịch nội dung ra sao, thiết kế phễu kiểu gì, giữ khách bằng cách nào.
>
> Điền sai một tham số ở đây thì hàng chục khuyến nghị phía sau sẽ sai theo. Điền xong nhớ chạy lại `/kiem-tra-cong 02`.

Chạy `/mo-hinh-kinh-doanh` để được phỏng vấn và điền tự động, hoặc điền tay theo hướng dẫn dưới.

---

## Tham số 1 — Loại sản phẩm chính

| Giá trị | Nghĩa là gì | Ví dụ |
|---|---|---|
| `so` | Sản phẩm số — làm một lần, bán nhiều lần, biên rất cao | Khoá học online, phần mềm, báo cáo, mẫu biểu |
| `dich-vu` | Có người phục vụ trực tiếp, năng lực giới hạn bởi số người | Đào tạo, tư vấn, spa, thi công, agency |
| `vat-ly` | Hàng hoá phải sản xuất, lưu kho, vận chuyển | Mỹ phẩm, thực phẩm, nội thất, thời trang |
| `hon-hop` | Hai loại trở lên, mỗi loại trên 25% doanh thu | Trung tâm dạy offline + bán khoá online |

**Điều khiển:** trọng số 12 bước · bước nào cần làm kỹ, bước nào lướt qua được.

| Bước | `so` | `dich-vu` | `vat-ly` |
|---|:--:|:--:|:--:|
| 05 Phễu | ●●● | ●● | ● |
| 06 Nội dung | ●●● | ●● | ●● |
| 08 Bán hàng | ●● | ●●● | ●●● |
| 09 Giao hàng | ● | ●●● | ●● |
| 10 Giữ khách | ●● | ●●● | ●●● |
| + Cung ứng | — | — | ●●● |

## Tham số 2 — Chu kỳ bán trung bình

Số ngày từ **lần chạm đầu tiên** tới **lúc khách thanh toán**. Nếu chưa đo, ước lượng từ 5–10 khách gần nhất.

**Điều khiển:** mọi ngưỡng thời gian trong hệ thống. Không còn con số cứng nào.

| Việc | Công thức |
|---|---|
| Giữ lead tối đa trước khi trả về nhóm chung | **1,5 × chu kỳ bán** |
| Thời hạn chạm lead nóng | 15 phút nếu chu kỳ < 30 ngày · 4 giờ nếu ≥ 30 ngày |
| Nhịp nhắc lại sau báo giá | **5% · 15% · 30%** của chu kỳ bán |
| Nhịp đọc số | < 30 ngày: tuần · 30–90: hai tuần · > 90: tháng |

> **Ví dụ:** chu kỳ 60 ngày → giữ lead 90 ngày · chạm nóng trong 4 giờ · nhắc lại sau 3, 9, 18 ngày · đọc số hai tuần một lần.

## Tham số 3 — Người mua có phải người dùng không

| Giá trị | Khi nào chọn |
|---|---|
| `co` | Người trả tiền cũng là người dùng sản phẩm |
| `khong` | Hai người khác nhau — phụ huynh/học sinh, công ty/nhân viên, người tặng/người nhận |

**Điều khiển:** số lớp chân dung khách. Nếu `khong`, `/customer-persona` chạy chế độ hai lớp và dựng thêm phần **cầu nối** — người dùng nói câu gì thì người mua quyết mua hoặc dừng.

## Tham số 4 — Nhu cầu theo mùa

| Giá trị | Khi nào chọn |
|---|---|
| `deu` | Nhu cầu trải tương đối đều cả năm |
| `co-mua` | Có tháng cao điểm rõ rệt — điền `thang-cao-diem` |

**Điều khiển:** lịch nội dung và lịch ngân sách. Nếu `co-mua`, `/content-plan-builder` dựng **lịch 12 tháng có cường độ khác nhau** thay vì lịch 30 ngày lặp lại, và dồn ngân sách quảng cáo vào 6–8 tuần trước mùa cao điểm.

## Tham số 5 — Có sở hữu điểm chạm không

> **Câu hỏi đúng là: giao dịch xảy ra ở đâu?** Không phải "khách biết đến mình từ đâu". Khách đến từ truyền miệng nhưng vẫn mua qua website của mình thì vẫn là `co`.

| Giá trị | Nghĩa là gì | Cách nhận biết |
|---|---|---|
| `co` | Giao dịch xảy ra trên nền tảng mình kiểm soát | Mình có tên, số điện thoại, email của khách sau khi mua |
| `ban-tren-san` | Giao dịch xảy ra trong Shopee, TikTok Shop, Lazada | Sàn giữ dữ liệu khách, mình chỉ thấy đơn hàng |
| `hon-hop` | Trên 25% doanh thu ở mỗi bên | Ghi rõ tỷ lệ trong phần mô tả |

**Chỉ chọn `hon-hop` khi thật sự có hai luồng giao dịch riêng** — vì nó buộc phải dựng và đo hai phễu. Nếu chỉ có nhiều nguồn traffic đổ về cùng một chỗ mua, đó vẫn là `co`.

**Điều khiển:** thiết kế phễu ở Bước 05.

- `co` → phễu cổ điển: quảng cáo → landing → thu thông tin → nuôi dưỡng → mua
- `ban-tren-san` → phễu nằm trong nền tảng. Trọng tâm chuyển sang: tối ưu trang sản phẩm, tốc độ phản hồi inbox, đánh giá, và **kéo khách ra kênh mình sở hữu sau khi mua** (Zalo, nhóm khách hàng)
- `hon-hop` → dựng hai phễu riêng, đo riêng

## Tham số 6 — Mô hình mua lại

| Giá trị | Nghĩa là gì | Chiến lược giữ khách |
|---|---|---|
| `khong` | Mua một lần rồi thôi | Tập trung vào giới thiệu và bán chéo |
| `lien-tuc` | Trả tiền định kỳ, có thể rời bất cứ lúc nào | Cảnh báo sớm, can thiệp trước khi rời |
| `theo-ky` | Có **điểm tái quyết định rời rạc** — cuối khoá, cuối hợp đồng, khi dùng hết | Dồn lực vào cửa sổ quyết định |

**Điều khiển:** cách chạy Bước 10.

- `lien-tuc` → `/churn-prevention-playbook` (chấm điểm sức khoẻ, can thiệp liên tục)
- `theo-ky` → chiến dịch tập trung vào **2 tuần trước điểm tái quyết định**. Nếu là hàng tiêu dùng, điền `chu-ky-tieu-dung-ngay` và chạy `/nhac-mua-lai-theo-chu-ky`

---

## Ba ví dụ đã điền

### Ví dụ A — Bán sản phẩm số, chu kỳ dài

```yaml
loai-san-pham: so
chu-ky-ban-ngay: 75
nguoi-mua-la-nguoi-dung: co
mua-vu: deu
so-huu-diem-cham: co
mo-hinh-mua-lai: theo-ky        # gói báo cáo gia hạn hằng năm — KỲ HẠN CỐ ĐỊNH
chu-ky-tieu-dung-ngay: 365
```

**Hệ thống sẽ tự điều chỉnh:** giữ lead 112 ngày · chạm nóng trong 4 giờ · nhắc lại sau báo giá vào ngày 4, 11, 23 · đọc số hai tuần một lần kèm phân tích theo nhóm khách vào cùng tháng · **không đọc doanh thu theo tuần** · nhắc gia hạn theo **kỳ hạn cố định** (30 / 14 / 3 ngày trước ngày hết hạn), không phải theo tỷ lệ chu kỳ.

### Ví dụ B — Dịch vụ đào tạo, có mùa, người mua ≠ người dùng

```yaml
loai-san-pham: dich-vu
chu-ky-ban-ngay: 21
nguoi-mua-la-nguoi-dung: khong
mua-vu: co-mua
thang-cao-diem: [5,6,7,8,12,1]
so-huu-diem-cham: co
mo-hinh-mua-lai: theo-ky
chu-ky-tieu-dung-ngay: 90       # mỗi khoá 3 tháng
```

**Hệ thống sẽ tự điều chỉnh:** giữ lead 32 ngày · chạm nóng trong 15 phút · nhắc lại sau 1, 3, 6 ngày · đọc số hằng tuần · **chân dung khách hai lớp** (phụ huynh + học sinh + cầu nối) · lịch nội dung 12 tháng dồn vào tháng 4–8 và 11–1 · Bước 09 và Bước 10 nâng lên trọng số cao nhất · nhắc tái ghi danh theo kỳ hạn cố định: 30 / 14 / 3 ngày trước khi hết khoá.

### Ví dụ C — Hàng vật lý, bán sàn, mua lặp lại

```yaml
loai-san-pham: vat-ly
chu-ky-ban-ngay: 3
nguoi-mua-la-nguoi-dung: co
mua-vu: co-mua
thang-cao-diem: [11,12,1]
so-huu-diem-cham: ban-tren-san
mo-hinh-mua-lai: theo-ky
chu-ky-tieu-dung-ngay: 50
```

**Hệ thống sẽ tự điều chỉnh:** giữ lead 4 ngày · chạm nóng trong 15 phút · nhắc lại sau 4 giờ, 11 giờ, 22 giờ · đọc số hằng tuần · phễu bỏ landing page, tập trung trang sản phẩm và tốc độ inbox, kéo khách ra Zalo sau mua · **bật `/ke-hoach-hang-hoa`** vì là hàng vật lý · nhắc mua lại theo chu kỳ tiêu dùng: ngày 40 / 48 / 58.

---

## Khi nào cập nhật lại file này

- Ra mắt dòng sản phẩm thuộc loại khác (đang bán dịch vụ, thêm khoá học online)
- Chu kỳ bán thay đổi trên 30% so với lần đo trước
- Mở kênh bán mới làm đổi tham số sở hữu điểm chạm
- Sau mỗi lần rà quý ở Bước 12

Mỗi lần đổi, ghi lý do vào `Decisions/` — vì thay đổi ở đây kéo theo thay đổi ở hàng chục chỗ khác.
