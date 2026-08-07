---
tags: [guide, huong-dan, hoc-vien]
type: guide
created: 2026-08-07
---

# Hướng Dẫn Toàn Tập — Vault Doanh Nghiệp

> Dành cho học viên lần đầu mở vault này. Đọc từ trên xuống, không cần biết gì về Obsidian hay lập trình.
> Đọc hết mất khoảng 25 phút. Nếu chỉ có 5 phút, đọc **Phần 1** và **Phần 11**.

---

## Phần 1 — Vault này là gì, trong 5 câu

1. Đây là **bộ não số của một doanh nghiệp**, lưu dưới dạng file văn bản (Markdown) mở bằng phần mềm Obsidian.
2. Nó không chỉ để **bạn** đọc — nó được thiết kế để **AI đọc hiểu**, rồi tự viết content, tự dựng phễu, tự phân tích số liệu cho đúng doanh nghiệp của bạn.
3. Bạn ra lệnh cho AI bằng **skill** — gõ `/tên-skill` hoặc chỉ cần mô tả việc muốn làm bằng tiếng Việt.
4. Vault hiện có **111 skill**: 97 skill tư vấn & vận hành (sinh ra ghi chú), 14 skill dựng landing page (sinh ra **mã nguồn website chạy được**, có thanh toán, có email, có chatbot).
5. Nguyên tắc sống còn: **AI chỉ thông minh bằng đúng lượng ngữ cảnh bạn nạp vào**. Vault trống thì AI đoán bừa. Vault đầy thì AI viết như người trong nhà.

### Khác gì so với việc chat với ChatGPT?

| Chat thường | Vault này |
|---|---|
| Mỗi lần chat phải kể lại doanh nghiệp mình là ai | Kể **một lần**, lưu vào `00. Business Context/`, mọi skill tự đọc |
| AI viết content chung chung, giọng ai cũng giống ai | AI đọc `Brand Voice` → viết đúng giọng thương hiệu của bạn |
| Nói xong là mất | Mọi kết quả thành file, tìm lại được, sửa được, dùng lại được |
| Không biết deal nào đang chạy, khách nào đã hứa gì | `People/`, `Meetings/`, `Decisions/` giữ toàn bộ lịch sử |
| Khuyên "follow up sau 3 ngày" cho mọi doanh nghiệp | Tính ngưỡng từ **chu kỳ bán thật** của bạn (xem Phần 5) |

---

## Phần 2 — Ba lớp kiến trúc, hiểu một lần dùng cả đời

Vault ghép **3 lớp** chồng lên nhau. Mỗi lớp trả lời một câu hỏi khác nhau.

```
┌──────────────────────────────────────────────────────┐
│  LỚP 1 — BUSINESS CONTEXT  (00. Business Context/)   │
│  "Doanh nghiệp này LÀ AI?"                           │
│  Định vị · khách hàng · giọng nói · sản phẩm · giá   │
│  → Mọi skill đọc lớp này TRƯỚC khi làm bất cứ gì     │
└──────────────────────────────────────────────────────┘
                        ↓
┌──────────────────────────────────────────────────────┐
│  LỚP 2 — PARA  (01→05)                               │
│  "Việc này CÓ ĐANG CHẠY không?"                      │
│  Inbox · Projects · Areas · Resources · Archive      │
└──────────────────────────────────────────────────────┘
                        ↓
┌──────────────────────────────────────────────────────┐
│  LỚP 3 — THỰC THỂ  (People, Companies, Meetings...)  │
│  "Việc này LIÊN QUAN ĐẾN AI?"                        │
│  Người · công ty · biên bản · quyết định             │
└──────────────────────────────────────────────────────┘
```

**Vì sao phải ghép ba lớp?**

- Chỉ có PARA → biết việc gì đang chạy, nhưng không biết deal này của khách nào. Gọi là *mồ côi quan hệ*.
- Chỉ có lớp thực thể → biết ai là ai, nhưng không biết cái gì đang cháy deadline. Gọi là *mồ côi trạng thái*.
- Thiếu Business Context → AI viết content hay nhưng **sai giọng, sai khách, sai giá**.

Ghép cả ba mới đủ cho AI tự vận hành.

---

## Phần 3 — Bản đồ thư mục: mỗi thư mục để làm gì

### 3.1 `00. Business Context/` — NGUỒN SỰ THẬT DUY NHẤT

Đây là thư mục quan trọng nhất vault. Điền sai ở đây thì hàng chục kết quả phía sau sai theo.

| File | Nội dung | Skill tự tạo ra nó |
|---|---|---|
| `Hồ Sơ Mô Hình Kinh Doanh.md` | **6 tham số điều khiển toàn hệ thống** — xem Phần 5 | `/mo-hinh-kinh-doanh` |
| `Chân Dung Doanh Nghiệp.md` | Định vị, khách hàng lý tưởng | `/hoan-tat-business-context` |
| `Brand Voice — Giọng Thương Hiệu.md` | Xưng hô, 4 thuộc tính giọng, từ nên/tránh, câu mẫu | `/brand-voice-guide` |
| `Business Model Canvas — [Tên].md` | 9 khối mô hình kinh doanh (Osterwalder) | `/mo-hinh-kinh-doanh` |
| `Business Model Canvas.canvas` | Bản vẽ trực quan 9 ô — mở bằng Obsidian Canvas | `/mo-hinh-kinh-doanh` |
| `Đánh Giá Mô Hình Kinh Doanh — [Tên].md` | Mâu thuẫn và rủi ro trong mô hình | `/mo-hinh-kinh-doanh` |
| `MHKD/Phân Khúc Khách Hàng/PK*.md` | Chi tiết từng nhóm khách (PK1, PK2, PK3…) | `/mo-hinh-kinh-doanh` |
| `MHKD/Giá Trị Cốt Lõi/GT*.md` | Chi tiết từng giá trị bán (GT1, GT2…) | `/mo-hinh-kinh-doanh` |
| `Sản Phẩm & Dịch Vụ/` | 1 file/gói: tính năng, **giá**, USP | `/hoan-tat-business-context` |
| `Chân Dung CEO — [Tên].md` | Thương hiệu cá nhân người sáng lập | `/hoan-tat-business-context` |
| `AI-Sale-Assistant.md` | AI **được** và **không được** tự làm gì | `/hoan-tat-business-context` |

> [!tip] Cách kiểm tra nhanh
> Gõ `/hoan-tat-business-context` — skill sẽ quét và báo bạn còn thiếu hồ sơ nào.

### 3.2 Lớp PARA — `01` đến `05`

| Thư mục | Nghĩa là gì | Ví dụ cụ thể |
|---|---|---|
| `01. Inbox/` | Bãi đáp tạm. Ghi vội, cuối ngày dọn về 0 | Chụp màn hình tin nhắn khách, ý tưởng nảy ra lúc lái xe |
| `02. Projects/` | **Có deadline cụ thể** | `[2026-09] Ra Mắt Gói Agent CSKH.md` |
| `03. Areas/` | **Trách nhiệm liên tục, không có ngày kết thúc** | Chăm sóc khách, chạy quảng cáo, đọc số hằng tuần |
| `04. Resources/` | Tham khảo, tái sử dụng | Nghiên cứu đối thủ, mẫu biểu, khung lý thuyết |
| `05. Archive/` | Việc đã đóng. **Chuyển vào, không bao giờ xoá** | Chiến dịch Tết 2026 đã kết thúc |

**Phân biệt Project và Area — chỗ hay nhầm nhất:**

- "Ra mắt gói mới trước 30/9" → **Project** (có ngày kết thúc)
- "Chăm sóc khách hàng" → **Area** (không bao giờ kết thúc)
- Project đóng lại thì **kết quả và bài học phải link về Area tương ứng**, đừng để nó chết trong Archive.

**Các nhánh con của `03. Areas/`:**

```
03. Areas/
  ├─ Sales Pipeline & CRM/        ← trạng thái deal, pipeline theo tháng
  ├─ Marketing Channels/          ← từng kênh đang chạy (FB, Google, Zalo, landing page)
  ├─ Brand & Content/
  │    └─ Content Đã Đăng/        ← nhật ký content đã lên sóng, 1 file/bài
  ├─ Customer Success & Retention/← chăm sóc sau bán, chống rời bỏ
  └─ Analytics & Reporting/       ← số liệu, báo cáo
       ├─ Báo Cáo Ngày/
       ├─ Báo Cáo Tuần/
       ├─ Báo Cáo Quý/
       ├─ Chăm Sóc Khách Hàng/    ← phễu chat, tốc độ phản hồi
       └─ Tương Tác Mạng Xã Hội/  ← follower, reach, engagement
```

**Các nhánh con của `04. Resources/`:**

```
04. Resources/
  ├─ Playbooks/                    ← sổ tay quy trình lặp lại
  ├─ Templates/                    ← mẫu biểu
  ├─ Frameworks/                   ← khung lý thuyết
  ├─ Market & Competitor Research/ ← nghiên cứu thị trường
  │    └─ Đối Thủ/                 ← 1 file/đối thủ, cập nhật theo thời gian
  ├─ Feedback & Chứng Thực/        ← lời khách nói, review, case study
  ├─ Landing Page & Thanh Toán/    ← tài liệu kỹ thuật (3 sơ đồ thuật toán)
  └─ Knowledge/
```

### 3.3 Lớp thực thể — ở gốc vault

| Thư mục | Ghi gì vào | Bắt buộc link tới |
|---|---|---|
| `People/` | 1 file/người: khách, lead, đối tác, nhân sự | Phân khúc khách (PK nào), công ty |
| `Companies/` | 1 file/công ty: khách doanh nghiệp, đối thủ, nhà cung cấp | Người liên hệ trong `People/` |
| `Meetings/` | Biên bản mỗi cuộc gặp/gọi/chat | **Bắt buộc**: `People/` + `Companies/` + dự án |
| `Decisions/` | Quyết định giá, kênh, ngân sách, pivot | Lý do + dữ liệu dẫn tới quyết định |
| `Daily/` | Nhật ký công việc 3–5 dòng/ngày | Việc đã làm hôm đó |
| `Nhật Ký CEO/` | Nhật ký cá nhân người sáng lập | — |
| `MOC/` | Mục lục sống, tổng hợp xuyên thư mục | Nhiều note khác |

> [!important] `Nhật Ký CEO/` có cơ chế riêng vê quyền riêng tư
> Khi viết content cho thương hiệu cá nhân, AI **chỉ được dùng** mục gắn `rieng_tu: no`.
> Ưu tiên đoạn có thẻ `#hat-giong-content`, `#cau-chuyen`, `#quan-diem`.

### 3.4 `output/` — ngoại lệ lớn nhất

Đây **không phải note**. Đây là **mã nguồn website thật** do nhóm 14 skill landing page sinh ra.

- Đã bị chặn khỏi Obsidian (`.obsidian/app.json` → `userIgnoreFilters`) và khỏi git (`.gitignore`).
- **Đừng gỡ hai dòng chặn đó** — nếu gỡ, Obsidian sẽ phải index hàng chục nghìn file `node_modules` và đơ máy.
- **Tuyệt đối không chạy `npm install` ở gốc vault.** Chỉ chạy bên trong `output/<slug>/landing-page/`.

### 3.5 File cấu hình — đừng sửa nếu chưa hiểu

| File/thư mục | Vai trò |
|---|---|
| `CLAUDE.md` | **Luật của vault.** AI đọc file này trước tiên, trước cả skill |
| `.claude/skills/` | 111 skill. Mỗi skill là một thư mục có `SKILL.md` |
| `.obsidian/` | Cấu hình Obsidian (giao diện, plugin, filter) |
| `.gitignore` | Danh sách file không đẩy lên git |

---

## Phần 4 — Trạng thái vault **hiện tại** (tính đến 2026-08-07)

**Toàn bộ khung thư mục ở Phần 3 nay đã tồn tại đầy đủ.** Mỗi thư mục có một file `_MOC` làm cửa vào và một file `[Mẫu]` để copy ra dùng.

Cửa vào toàn vault: [[MOC Tổng — Bản Đồ Vault]].

### Đã có nội dung thật

| Thư mục | Có gì |
|---|---|
| `00. Business Context/` | [[Hồ Sơ Mô Hình Kinh Doanh]] · [[Chân Dung Doanh Nghiệp]] · [[Brand Voice — Giọng Thương Hiệu]] · [[Định Vị Thương Hiệu]] · [[AI-Sale-Assistant]] · [[Business Model Canvas — Rocket Agent]] + bản vẽ Canvas · [[Đánh Giá Mô Hình Kinh Doanh — Rocket Agent]] · 3 phân khúc (PK1–PK3) · 4 giá trị cốt lõi (GT1–GT4) · **6 gói sản phẩm** |
| `03. Areas/` | Đủ 5 Area, mỗi Area có MOC. Sales Pipeline có mẫu Pipeline Tháng; Analytics có 4 nhánh báo cáo |
| `04. Resources/` | Đủ 7 nhánh: Playbooks · Templates · Frameworks · Market & Competitor Research · Feedback & Chứng Thực · Landing Page & Thanh Toán · Knowledge |
| `01. Inbox/` `02. Projects/` `05. Archive/` `Daily/` `Nhật Ký CEO/` `MOC/` | Đã dựng, có MOC hướng dẫn + mẫu |
| `People/` `Companies/` `Meetings/` `Decisions/` | Có **file mẫu**, chưa có dữ liệu thật |

### Nhưng: chưa có file nào được chủ doanh nghiệp xác nhận

Đây là điều quan trọng nhất phải hiểu về vault này lúc này.

Toàn bộ `00. Business Context/` đang ở trạng thái **`da-dien-tam`** — AI dựng từ nghiên cứu thị trường (có nguồn thật) cộng với suy luận (không có nguồn).

| Loại thông tin | Độ tin |
|---|---|
| Số liệu thị trường (1,1 triệu doanh nghiệp, luật dữ liệu 2025, mặt bằng lương CSKH…) | ✅ **Fact** — có nguồn, xem mục "Nguồn dữ liệu đã dùng" trong canvas |
| Phân khúc, giá trị cốt lõi, định vị | 🔶 **Suy luận** từ số liệu trên |
| Giá, persona, CAC, LTV, chu kỳ bán | ⚠️ **Giả định** — chưa có một giao dịch thật nào |

### Ba con số cả hệ thống đang đứng lên mà chưa ai đo

| # | Giả định | Đang dùng | Đo khi nào |
|---|---|---|---|
| 1 | **Chu kỳ bán** | 45 ngày | Sau 5–10 khách đầu tiên |
| 2 | **Giữ khách** | 24–30 tháng | Từ tháng thứ 6 |
| 3 | **Thị trường chấp nhận giá 3,9–29 triệu đ/tháng** | chưa kiểm chứng | Sau ~5 buổi soi quy trình |

> [!danger] Số 1 nguy hiểm nhất
> `chu-ky-ban-ngay: 45` điều khiển **mọi ngưỡng thời gian** của hệ thống — giữ lead 68 ngày, chạm nóng 4 giờ, nhắc lại ngày 2/7/14, đọc số hai tuần. Sai con số này là sai hàng chục khuyến nghị phía sau.
> Đo lại rồi đổi `trang-thai` trong [[Hồ Sơ Mô Hình Kinh Doanh]] thành `da-dien`.

### Ba việc cần làm sớm nhất

| # | Việc | Vì sao gấp |
|---|---|---|
| 1 | **Chủ doanh nghiệp xác nhận 6 tham số** | Xem cảnh báo ở trên |
| 2 | **Chốt giá 6 gói** rồi ghi vào `Decisions/` | Chưa chốt thì không báo giá khách được — mọi giá hiện tại đều mang nhãn "không dùng để báo khách" |
| 3 | **Chốt phí vượt hạn mức** cho mọi gói | 🔴 Chưa gói nào có. Bán hợp đồng đầu tiên khi chưa có nó là tự đặt bẫy biên lợi nhuận: chi phí gọi mô hình AI là chi phí **biến đổi**, khách càng hài lòng càng dùng nhiều càng lỗ |

### Ba lỗ hổng còn lại

1. **Chưa có bằng chứng nào** — không case study, không hội thoại mẫu, không khách tham chiếu. Đây là lỗ hổng lớn nhất của hệ thống bán hàng.
2. **Chưa có file đối thủ nào** — cổng Xong Bước 03 yêu cầu kể được mạnh yếu của 3 đối thủ gần nhất, có dẫn chứng từ khách.
3. **Chưa có sổ tay nào trong `Playbooks/`** — ba cái cấp bách nhất: kịch bản buổi soi quy trình, sổ tay xử lý từ chối, kịch bản chốt đơn Zalo.

→ Chạy `/hoan-tat-business-context`, `/brand-voice-guide`, `/pricing-strategy` để chốt phần ngữ cảnh. Sau đó `/chan-doan-nhanh` để biết làm gì tiếp.

---

## Phần 5 — 6 tham số điều khiển: thứ quan trọng nhất phải hiểu

Hệ thống này **không có con số thời gian cố định nào**. Không có "follow up sau 3 ngày" mặc định. Mọi ngưỡng đều tính ra từ 6 tham số trong [[Hồ Sơ Mô Hình Kinh Doanh]].

| # | Tham số | Các giá trị | Nó điều khiển cái gì |
|:--:|---|---|---|
| 1 | `loai-san-pham` | `so` · `dich-vu` · `vat-ly` · `hon-hop` | Bước nào trong 12 bước cần làm kỹ, bước nào lướt được |
| 2 | `chu-ky-ban-ngay` | số ngày từ chạm đầu tới lúc trả tiền | **Mọi ngưỡng thời gian** trong toàn hệ thống |
| 3 | `nguoi-mua-la-nguoi-dung` | `co` · `khong` | Chân dung khách 1 lớp hay 2 lớp |
| 4 | `mua-vu` | `deu` · `co-mua` | Lịch nội dung 30 ngày lặp lại hay 12 tháng có cường độ |
| 5 | `so-huu-diem-cham` | `co` · `ban-tren-san` · `hon-hop` | Kiểu phễu: cổ điển hay phễu trong sàn TMĐT |
| 6 | `mo-hinh-mua-lai` | `khong` · `lien-tuc` · `theo-ky` | Cách giữ khách: can thiệp liên tục hay dồn vào cửa sổ gia hạn |

### Tham số 2 quan trọng nhất — mọi ngưỡng đẻ ra từ đây

| Việc | Công thức | Ví dụ: chu kỳ 45 ngày |
|---|---|---|
| Giữ lead tối đa trước khi trả về nhóm chung | 1,5 × chu kỳ bán | **68 ngày** |
| Thời hạn chạm lead nóng | 15 phút nếu < 30 ngày · 4 giờ nếu ≥ 30 ngày | **trong 4 giờ** |
| Nhắc lại sau khi gửi báo giá | 5% · 15% · 30% chu kỳ bán | **ngày 2 · ngày 7 · ngày 14** |
| Nhịp đọc số | < 30 ngày: tuần · 30–90: hai tuần · > 90: tháng | **hai tuần một lần** |

> [!danger] Quy tắc vàng
> **Nếu một ngưỡng thấy sai, đừng sửa riêng ngưỡng đó — hãy xem lại `chu-ky-ban-ngay`.**
> Sửa lẻ từng ngưỡng sẽ làm hỏng tính nhất quán của toàn hệ thống.
>
> Nếu file này chưa được điền, AI **phải hỏi bạn chu kỳ bán trước** khi đưa ra bất kỳ ngưỡng nào. Đừng để nó mặc định 14 ngày.

### Tham số 3 — cái hay bị bỏ sót nhất

`nguoi-mua-la-nguoi-dung: khong` nghĩa là **người trả tiền và người dùng là hai người khác nhau**: phụ huynh/học sinh, chủ doanh nghiệp/nhân viên sale, người tặng/người nhận.

Khi đó `/customer-persona` chạy **chế độ hai lớp** và phải dựng thêm phần **cầu nối** — người dùng nói câu gì thì người mua quyết mua hoặc dừng. Bỏ qua phần này là lý do phổ biến khiến sản phẩm B2B bán được nhưng không ai dùng.

---

## Phần 6 — Khung Vận Hành A-Z: 12 bước

Toàn bộ hệ thống được tổ chức quanh 12 bước. Mỗi bước có một **cổng Xong** — điều kiện phải đạt mới đi tiếp.

| Bước | Tên | Câu hỏi cốt lõi | Skill chính |
|:--:|---|---|---|
| 01 | Nền Móng | Ai là người chốt cuối về giá và ngân sách? | `/mo-hinh-kinh-doanh` |
| 02 | Định Vị | Bán gì, cho ai, khác đối thủ chỗ nào — nói trong 1 câu? | `/brand-positioning-builder` |
| 03 | Nghiên Cứu | 3 đối thủ gần nhất mạnh yếu ở đâu? | `/phan-tich-doi-thu`, `/nghien-cuu-thi-truong` |
| 04 | Offer & Giá | Bán bao nhiêu đơn một tháng thì hoà vốn? | `/thiet-ke-offer`, `/pricing-strategy`, `/breakeven-analysis` |
| 05 | Phễu | Từ người lạ tới lúc mua, khách đi qua những bước nào? | `/sales-funnel-builder`, `/customer-journey-map` |
| 06 | Nội Dung | Nội dung tháng này theo kế hoạch hay tới đâu nghĩ tới đó? | `/content-pillar-builder` → `/content-plan-builder` |
| 07 | Quảng Cáo | Một khách mới tốn bao nhiêu? Ngưỡng dừng là bao nhiêu? | `/ads-strategy-planner`, `/ad-spend-calculator` |
| 08 | Bán Hàng | Người mới vào mất bao lâu để chốt đơn đầu? | `/sales-script`, `/objection-handler` |
| 09 | Giao Hàng | Người giỏi nhất nghỉ 1 tuần, chất lượng có tụt không? | `/sop-builder`, `/onboarding-flow` |
| 10 | Giữ Khách | Bao nhiêu % khách quay lại? Vì sao khách rời? | `/churn-prevention-playbook` |
| 11 | Đo Lường | Tháng trước tăng hay giảm — và **vì sao**? | `/kpi-dashboard`, `/do-luong-tracking` |
| 12 | Cải Tiến | 3 tháng qua có quy trình nào mới được viết ra không? | `/retrospective`, `/chan-doan-nhanh` |

### Bạn nên bắt đầu ở bước nào?

| Tình huống | Làm gì |
|---|---|
| Doanh nghiệp mới, dưới 1 năm | Đi **tuần tự từ Bước 01**. Không nhảy bước |
| Đã chạy từ 2 năm trở lên, có doanh thu | Chạy `/chan-doan-nhanh` — 12 câu hỏi, chấm điểm, chỉ ra **2–3 bước yếu nhất** |
| Muốn kiểm tra một bước đã đạt cổng Xong chưa | `/kiem-tra-cong <số bước>` hoặc `/kiem-tra-cong tất cả` |

> [!tip] Ba luật khi chọn bước để sửa
> 1. **Bước nền hỏng thì sửa nền trước.** Nếu Bước 02 (Định vị) hoặc 04 (Offer & Giá) yếu, sửa chúng trước mọi bước khác — vì Bước 06–08 xây trên nền của chúng.
> 2. **Tối đa 3 bước một đợt.** Nhiều hơn là không ai làm nổi.
> 3. **Ưu tiên bước chặn dòng tiền.** Nếu 04 hoặc 08 hỏng thì tiền đang chảy ra ngoài mỗi ngày.

---

## Phần 7 — Skill: cách gọi và toàn bộ danh mục

### 7.1 Ba cách gọi skill

1. **Gõ tên trực tiếp:** `/thiet-ke-offer`
2. **Mô tả bằng tiếng Việt:** "giúp tôi đóng gói lại gói dịch vụ để dễ bán hơn" → AI tự nhận skill
3. **Không biết dùng skill nào:** gọi `/fullstack-marketing-operator` — skill này điều phối và chỉ đường sang skill đúng

### 7.2 Danh mục 111 skill

#### Nhóm 01 — Chiến Lược & Điều Hành (9)

| Skill | Làm gì |
|---|---|
| `/mo-hinh-kinh-doanh` | Phỏng vấn 9 ô mô hình kinh doanh, tự sinh toàn bộ `00. Business Context/` + bản vẽ. **Chạy đầu tiên khi mới mở vault** |
| `/hoan-tat-business-context` | Quét xem còn thiếu hồ sơ nào, phỏng vấn bù |
| `/chan-doan-nhanh` | 12 câu hỏi, chấm điểm 12 bước, chỉ ra 2–3 bước yếu nhất |
| `/fullstack-marketing-operator` | Điều phối tổng thể, chỉ đường sang skill đúng |
| `/customer-persona` | Chân dung khách chi tiết (tự chạy 2 lớp nếu người mua ≠ người dùng) |
| `/nghien-cuu-thi-truong` | Nghiên cứu cầu, khả năng chi trả, chấm điểm ngách 100, khuyến nghị làm/không làm |
| `/phan-tich-doi-thu` | Phân tích đối thủ chỉ dùng dữ liệu công khai, không cần công cụ trả phí |
| `/swot-analysis` | SWOT có sắp thứ tự ưu tiên, đối chiếu chéo 4 ô |
| `/decision-matrix` | Ma trận quyết định có trọng số — tách cảm tính khỏi lựa chọn |

#### Nhóm 02 — Thương Hiệu & Thiết Kế (2)

| Skill | Làm gì |
|---|---|
| `/brand-positioning-builder` | Định vị: khách ưu tiên, bối cảnh cạnh tranh, điểm khác biệt, lời hứa |
| `/brand-voice-guide` | Cẩm nang giọng: xưng hô, 4 thuộc tính, từ nên/tránh, câu mẫu |

#### Nhóm 03 — Nội Dung & Sáng Tạo (10)

| Skill | Làm gì |
|---|---|
| `/content-pillar-builder` | Trụ cột nội dung — **chạy trước** `/content-plan-builder` |
| `/content-ideation` | Ngân hàng ý tưởng bám trụ cột |
| `/content-plan-builder` | Kế hoạch nội dung đa kênh có nhịp, phụ thuộc, người thực hiện |
| `/content-copywriter` | Viết nội dung theo nấc nhận thức + giọng thương hiệu |
| `/content-repurpose` | Biến 1 nội dung gốc thành nhiều định dạng |
| `/blog-post` | Bài blog dài chuẩn SEO, duyệt dàn ý trước |
| `/caption-writer` | Caption theo từng nền tảng, kèm hashtag, giới hạn ký tự |
| `/hook-generator` | Câu mở đầu gây chú ý cho mọi định dạng |
| `/video-script` | Kịch bản video quay được ngay |
| `/landing-page-copy` | Nội dung landing page (cho trang **người khác dựng**) |

#### Nhóm 04 — Mạng Xã Hội & SEO (2)

`/social-media-calendar` — lịch đăng riêng từng nền tảng · `/seo-competitor-analysis` — từ khoá trùng, khoảng trống nội dung, backlink

#### Nhóm 05 — Quảng Cáo Trả Phí (10)

| Skill | Làm gì |
|---|---|
| `/ads-strategy-planner` | Vai trò quảng cáo, cấu trúc phễu, phân bổ ngân sách |
| `/ad-spend-calculator` | Tính ngân sách từ mục tiêu doanh thu ngược về |
| `/ads-copywriting` | Bộ nội dung quảng cáo theo tầng phễu |
| `/ads-testing-designer` | Ma trận thử nghiệm có giả thuyết + quy tắc quyết định |
| `/ads-performance-diagnostic` | Chẩn đoán điểm nghẽn từ phân phối tới doanh thu |
| `/facebook-ad-campaign` · `/google-ads-campaign` | Chiến dịch cụ thể từng nền tảng |
| `/media-buy-plan` | Ngân sách đa kênh, ROAS kỳ vọng |
| `/retargeting-strategy` | Tiếp thị lại theo tầng phễu, giới hạn tần suất |
| `/sales-page` · `/tripwire-offer` | Trang bán hàng dài · offer mồi giá thấp |

#### Nhóm 06 — Email & Tự Động Hoá (5)

`/email-sequence` · `/win-back-campaign` · `/referral-program` · `/loyalty-program` · `/testimonial-collector`

#### Nhóm 07 — Bán Hàng & Phễu (21) — nhóm lớn nhất

| Skill | Làm gì |
|---|---|
| `/ghi-cuoc-gap` | **Ghi một lần, tự cập nhật bốn chỗ.** Xem mục 7.3 |
| `/sales-funnel-builder` | Phễu bán hàng: giai đoạn, điểm chuyển đổi, nội dung tương ứng |
| `/customer-journey-map` | Hành trình từ chưa biết tới giới thiệu cho người khác |
| `/thiet-ke-offer` | Đóng gói offer để **báo giá, bán qua tư vấn** |
| `/pricing-strategy` · `/bundle-creator` | Chiến lược giá · combo sản phẩm |
| `/lead-magnet` | Mồi thu lead + landing page kèm theo |
| `/phan-bo-va-cham-diem-lead` | Chấm điểm lead nóng lạnh, luật chia lead, thời hạn |
| `/discovery-call-script` | Buổi tư vấn đầu: sàng lọc, khai thác điểm đau, chốt bước tiếp |
| `/sales-script` | Kịch bản gọi điện, video call, tin nhắn |
| `/chot-don-qua-zalo` · `/chot-don-qua-inbox` | Kịch bản chốt đơn riêng cho Zalo · Facebook/IG/TikTok Shop |
| `/objection-handler` | Sổ tay xử lý từ chối theo nhóm phản đối |
| `/sales-battlecard` | Bảng đấu cạnh tranh cho đội sale |
| `/proposal-writer` | Đề xuất dự án hoàn chỉnh từ cuộc trao đổi phạm vi |
| `/service-guarantee` | Cam kết dịch vụ, điều khoản, trường hợp loại trừ |
| `/quan-ly-doi-sale` | Chỉ số từng người, nhịp họp ngày/tuần, cách chấm |
| `/win-loss-analysis` | Phân tích thắng thua, bộ câu hỏi phỏng vấn |
| `/conversion-system-optimizer` | Tối ưu landing, biểu mẫu, CTA, điểm bàn giao |
| `/offer-message-audit` | Rà độ rõ, phù hợp, khác biệt, đáng tin của offer |
| `/webinar-sales-script` | Kịch bản webinar bán hàng |

#### Nhóm 08 — Chăm Sóc & Giữ Khách (8)

`/onboarding-flow` · `/customer-success-playbook` · `/customer-health-score` · `/churn-prevention-playbook` · `/nhac-mua-lai-theo-chu-ky` · `/complaint-resolution` · `/voice-of-customer` · `/crm-lifecycle-builder`

#### Nhóm 10 — Đào Tạo & Sản Phẩm Số (4)

`/course-outline` · `/lesson-plan` · `/workshop-builder` · `/webinar-planner`

#### Nhóm 11 — Vận Hành & Công Nghệ (9)

| Skill | Làm gì |
|---|---|
| `/kiem-tra-cong` | Chấm cổng Xong của một bước bằng **bằng chứng thật trong vault** |
| `/sop-builder` | Phỏng vấn cách bạn đang làm → xuất quy trình chuẩn |
| `/delegation-framework` | Ma trận trách nhiệm, mẫu bàn giao, leo thang |
| `/quality-assurance-checklist` | Checklist đạt/không đạt |
| `/retrospective` | Rút kinh nghiệm sau dự án/chiến dịch |
| `/process-automation-audit` · `/ai-use-case-finder` | Tìm chỗ tự động hoá · tìm chỗ áp dụng AI |
| `/ke-hoach-hang-hoa` | Dự báo bán, ngưỡng đặt lại hàng (**chỉ khi bán hàng vật lý**) |
| `/viet-hoa-skill` | Dịch SKILL.md từ tiếng Anh sang tiếng Việt |

#### Nhóm 12–14 — Nhân Sự · Tài Chính · Pháp Lý (4)

`/training-manual` · `/breakeven-analysis` · `/unit-economics` · `/tuan-thu-nganh-vn` (rủi ro quảng cáo theo ngành tại Việt Nam: mỹ phẩm, TPCN, giáo dục…)

#### Nhóm 15 — Dữ Liệu & Đo Lường (11)

| Skill | Làm gì |
|---|---|
| `/marketing-measurement-designer` | **Thiết kế hệ đo lường TRƯỚC khi phân tích** — cây mục tiêu, KPI, công thức |
| `/do-luong-tracking` | Cài GA4, GTM, kế hoạch tracking |
| `/kpi-dashboard` | Dashboard chỉ số, mục tiêu, chỉ báo trạng thái |
| `/marketing-performance-analysis` | Phân tích theo mục tiêu, phễu, thời gian, phân khúc |
| `/marketing-root-cause` | Truy nguyên nhân gốc khi chỉ số xấu đi |
| `/marketing-report-writer` | Báo cáo trả lời trước, có số, có biểu đồ, có hành động |
| `/conversion-funnel-analysis` | Vẽ phễu, tìm chỗ rơi rớt |
| `/attribution-model` | Kênh nào **thật sự** tạo ra đơn hàng |
| `/cohort-analysis` | Nhóm khách theo kỳ, quy luật giữ chân |
| `/thu-nghiem-ab` | Giả thuyết, cỡ mẫu, ý nghĩa thống kê |
| `/nps-survey` · `/chuan-bi-hop-tuan` | Đo mức sẵn sàng giới thiệu · sinh nghị trình họp từ số liệu trong vault |

#### Nhóm landing page — 14 skill sinh **mã nguồn** → xem Phần 8

### 7.3 `/ghi-cuoc-gap` — skill bạn sẽ dùng nhiều nhất

Sau mỗi lần trao đổi với khách, đừng gõ tay bốn chỗ. Chỉ cần kể lại bằng lời tự nhiên:

> *"Sáng nay gọi cho chị Lan bên công ty ABC, chị quan tâm gói CSKH nhưng lo nhân viên không chịu dùng. Hẹn demo thứ 5 tuần sau."*

Skill tự làm 4 việc:

1. Tạo biên bản trong `Meetings/`
2. Cập nhật hồ sơ khách trong `People/` + `Companies/`
3. Chuyển trạng thái trong `03. Areas/Sales Pipeline & CRM/`
4. Lưu câu khách nói vào `04. Resources/Feedback & Chứng Thực/Thư Viện Lời Khách.md`

> **Ma sát ghi chép là nguyên nhân số một khiến hệ thống chết.** Luôn chọn đường ít gõ nhất.

### 7.4 Chọn skill khi có hai skill trùng vai

Vài cặp skill nghe giống nhau. Chọn theo bảng này, **đừng chạy cả hai**:

| Việc cần làm | Dùng | Không dùng |
|---|---|---|
| Nghiên cứu ngách để **quyết định có làm sản phẩm không** | `/nghien-cuu-thi-truong` | `/market-research` |
| Nghiên cứu ngách để **lấy đầu vào cho pipeline landing page** | `/market-research` | `/nghien-cuu-thi-truong` |
| Đóng gói offer để **bán trên landing page** | `/biz-offer-alex-hormozi` (sinh `offer.json`) | `/thiet-ke-offer` |
| Đóng gói offer để **báo giá, bán qua tư vấn** | `/thiet-ke-offer` | `/biz-offer-alex-hormozi` |
| Dựng trang bán hàng **chạy được, có thanh toán** | `/ui-ux-pro-max` | `/landing-page-copy`, `/sales-page` |
| Viết copy cho trang **người khác sẽ dựng** (Ladipage, Wix) | `/landing-page-copy` hoặc `/sales-page` | `/ui-ux-pro-max` |

**Hai skill đã ngừng dùng:** `/biz-sales-page-layout` và `/biz-sales-page-copy` (deprecated 2026-05-14). Chúng vẫn còn trong vault nhưng không nằm trong quy trình chuẩn — mọi việc dựng trang bán hàng giờ đi qua `/ui-ux-pro-max`.

### 7.5 Cảnh báo: 111 skill là **vượt ngưỡng khuyến nghị**

Mỗi skill bật lên đều chiếm bộ nhớ ngữ cảnh của AI. Ngưỡng lành mạnh là **dưới 60**. Ở mức 111, AI vẫn chạy nhưng **chọn skill kém chính xác hơn**.

**Cách gỡ khi thấy chậm:** tạo thư mục `30. Thư Viện Skill/_Kho Skill/`, chuyển skill ít dùng sang đó, chỉ giữ trong `.claude/skills/` những skill của giai đoạn đang làm.

Ví dụ khi tập trung làm landing page thì tắt bớt nhóm `ads-*`, `marketing-*`, `lesson-plan`, `course-outline`, `workshop-builder`.

---

## Phần 8 — Pipeline landing page: 14 skill dựng ra website thật

Đây là ngoại lệ lớn nhất vault. 14 skill này **không viết ghi chú** — chúng dựng một website Next.js chạy được, có thanh toán VietQR, có email tự động, có chatbot, có trang quản trị.

**Vault vẫn là nơi ra quyết định. `output/` là nơi mã chạy.**

### 8.1 Thứ tự chạy — đừng nhảy bước

```
/market-research                  → 01-niche-research.html + .json
        ↓
/biz-offer-alex-hormozi           → offer.json + conversion-copy.md
        ↓
/ui-ux-pro-max                    → dựng Next.js vào output/<slug>/landing-page/
        ↓
/biz-setup-sepay-payment          → thanh toán VietQR + lib/leads-supabase.ts
        ↓
/biz-email-setup                  → email tự động qua SMTP
        ↓
/biz-telegram-payment-notify      → báo Telegram khi có đơn
        ↓
/biz-nextjs-chatbot-openrouter    → chatbot tư vấn góc màn hình
        ↓
/biz-deploy-vercel                → lên sóng
        ↓
/biz-admin-leads-dashboard        → trang /admin xem lead, gửi email hàng loạt
```

**Mỗi skill đọc đầu ra của skill trước.** Chạy `/biz-email-setup` trước `/biz-setup-sepay-payment` sẽ không có chỗ để gắn vào.

**Ba skill nâng cấp — chạy sau khi pipeline lõi đã xong:**

| Skill | Làm gì | Điều kiện |
|---|---|---|
| `/biz-affiliate-system` | Tiếp thị liên kết: link `?aff=CODE`, cookie 30 ngày, hoa hồng theo bậc, portal đối tác | Cần Sepay + Supabase đã chạy |
| `/biz-admin-google-auth` | Đổi `/admin` từ popup mật khẩu sang đăng nhập Google + danh sách cho phép | Cần `/biz-admin-leads-dashboard` |
| `/biz-i18n-landing-page` | Đa ngôn ngữ, nút chuyển ngôn ngữ, không đổi URL | Cần trang đã build xong |

### 8.2 Nối pipeline với phần còn lại của vault — chỗ dễ hỏng nhất

Lỗi phổ biến nhất: chạy pipeline xong rồi **quên ghi tri thức ngược vào vault**, để mọi thứ nằm chết trong `output/`.

**Trước khi chạy — phải đọc từ vault:**

| Skill | Đọc trước |
|---|---|
| `/market-research` | `Hồ Sơ Mô Hình Kinh Doanh.md` + `MHKD/Phân Khúc Khách Hàng/PK*.md` |
| `/biz-offer-alex-hormozi` | `MHKD/Giá Trị Cốt Lõi/GT*.md` + `Sản Phẩm & Dịch Vụ/` (giá hiện tại) + Business Model Canvas |
| `/ui-ux-pro-max` | `Brand Voice` — **màu, font, giọng chữ phải khớp thương hiệu**, không lấy mặc định của skill |
| `/biz-email-setup`, `/biz-nextjs-chatbot-openrouter` | `Brand Voice` + `AI-Sale-Assistant.md` (AI được hứa gì, không được hứa gì) |

**Sau khi chạy — phải ghi ngược vào vault:**

| Kết quả | Ghi vào |
|---|---|
| Kết luận nghiên cứu ngách, quyết định làm/không làm | `04. Resources/Market & Competitor Research/` |
| Offer đã chốt: giá, bonus, bảo hành, khan hiếm | `00. Business Context/Sản Phẩm & Dịch Vụ/[Tên gói].md` |
| **Quyết định giá bán** | `Decisions/` — **hỏi chủ doanh nghiệp xác nhận trước** |
| URL trang đã lên sóng, ngày lên, phiên bản | `03. Areas/Marketing Channels/` |
| Lead thu được, tỷ lệ chuyển đổi | `03. Areas/Sales Pipeline & CRM/` + `Analytics & Reporting/` |
| Chiến dịch có deadline gắn với trang | `02. Projects/[YYYY-MM] [Tên chiến dịch].md` |

> Trang đã lên sóng mà **không có note nào trong vault trỏ tới nó** là một note mồ côi ngược — vi phạm nguyên tắc số 1.

### 8.3 Quy ước bắt buộc khi sinh mã

- **Chữ khách đọc được: tiếng Việt, xưng "anh/chị"** — copy trang, email, thông báo lỗi, tin Telegram. Tên biến và tên hàm giữ tiếng Anh.
- **Giá lẻ theo kiểu VND:** `499.000đ`, `999.000đ` — không dùng USD, không dùng số tròn.
- **Regex số điện thoại là `^(0|\+84)[0-9]{9}$`** — dùng ở cả client lẫn server, **không được nới lỏng**.
- **Form đúng ba trường:** họ tên, SĐT, email. Thêm trường phải có lý do rõ ràng.
- **Skill đề xuất, người dùng chọn.** Skill không được tự chốt bonus, bảo hành hay giá.
- **Không emoji trong mã và trong commit** (emoji trong đối thoại thì được).

### 8.4 Chạy mã

```bash
cd output/<slug>/landing-page
npm install
npm run dev      # http://localhost:3000
npm run build    # cổng kiểm tra duy nhất — không có test, không có lint
```

> [!danger] Không bao giờ chạy `npm install` ở gốc vault
> Không có `package.json` ở đó, và `node_modules` rơi vào gốc vault sẽ làm Obsidian đơ.

### 8.5 Năm dịch vụ bên ngoài cần biết

| Dịch vụ | Vai trò | Lưu ý |
|---|---|---|
| **Supabase** | Lưu lead và đơn hàng (4 bảng: `leads`, `phone_index`, `order_counter`, `webhook_dedup`) | Dùng `list_tables` trước khi đổi cấu trúc; ưu tiên `apply_migration` hơn `execute_sql` |
| **Sepay** | Sinh mã VietQR, bắn webhook khi khách chuyển khoản | URL webhook cấu hình trên trang quản trị Sepay, **không nằm trong mã** |
| **Vercel** | Nơi trang chạy thật | `.vercel/` đã gitignore |
| **OpenRouter** | Mô hình cho chatbot | Khoá trong `.env.local`, không commit |
| **SMTP** | Gửi email tự động (Gmail, Resend, SendGrid, Brevo…) | Chọn nhà cung cấp ở bước `/biz-email-setup` |

### 8.6 Tài liệu kỹ thuật đọc trước khi sửa

Ba sơ đồ thuật toán nằm ở [[_MOC Landing Page & Thanh Toán]]:

- [[Sơ Đồ Thuật Toán — Landing Page & Supabase]] — toàn bộ luồng thanh toán và webhook, vòng đời trường `status` (`pending` 7 ngày → `paid` 90 ngày → `expired` tự dọn bằng pg_cron). **Đọc trước khi sửa bất cứ thứ gì liên quan đơn hàng.**
- [[Sơ Đồ Thuật Toán — Hệ Thống Affiliate]] — gán đơn theo last-touch, cách tính hoa hồng.
- [[Sơ Đồ Thuật Toán — Cấp License Sản Phẩm Số (ví dụ Revit)]] — ví dụ đầy đủ hệ thống cấp mã bản quyền.

---

## Phần 9 — Bảy quy tắc bắt buộc

### 1. Mọi thứ bằng tiếng Việt

Trả lời, nội dung file, tiêu đề, heading, tên cột bảng, nhãn biểu đồ, tên file — **tất cả tiếng Việt có dấu**.

Một số skill nhập từ thư viện nước ngoài còn phần hướng dẫn nội bộ bằng tiếng Anh. Đó chỉ là *hướng dẫn cho AI*. **Đầu ra luôn phải là tiếng Việt.**

**Ngoại lệ được giữ tiếng Anh:**
- Thuật ngữ đã thành chuẩn: `SEO`, `ROAS`, `CPM`, `CTR`, `CTA`, `landing page`, `email`, `webinar`, `pipeline`
- Mã skill (`/blog-post`), tên trường frontmatter (`tags`, `type`), tên file cấu hình
- Đoạn mã, tên hàm, URL, mã màu
- **Mọi thứ bên trong `output/`** — trừ chữ khách hàng đọc được

Viết cho **chủ doanh nghiệp Việt Nam**: câu ngắn, không dịch máy, không sính chữ.

### 2. Không note mồ côi

Mọi note phải link ra ít nhất một note khác bằng `[[Tên Note]]`. Biên bản trong `Meetings/` **bắt buộc** link tới `People/` + `Companies/` + dự án liên quan.

### 3. Không bịa số liệu

Không có dữ liệu thì ghi rõ **"chưa có dữ liệu"** và hỏi người dùng. Không tự chế con số cho đẹp báo cáo.

### 4. Tách fact / suy luận / giả định

Khi phân tích, đánh dấu rõ:
- **Số liệu thật** — đo được, có nguồn
- **Suy luận** — AI rút ra từ số liệu
- **Giả định** — chưa kiểm chứng

Ví dụ có thật trong vault: `chu-ky-ban-ngay: 45` được đánh dấu **⚠️ GIẢ ĐỊNH**.

### 5. Không xoá

Việc đã xong thì **chuyển sang `05. Archive/`**. Không xoá bao giờ.

### 6. Quyết định về tiền phải có xác nhận

Giá, ngân sách, cam kết với khách — luôn hỏi xác nhận chủ doanh nghiệp **trước khi** ghi vào `Decisions/`.

### 7. Tiền tệ mặc định là VND

Định dạng theo kiểu Việt Nam: `1.000.000 đ`. Nếu skill gốc dùng USD, quy đổi hoặc ghi rõ đơn vị.

---

## Phần 10 — Quy ước đặt tên file

| Loại | Định dạng | Ví dụ |
|---|---|---|
| Content đã đăng | `YYYY-MM-DD — [Kênh] — [Tên bài].md` | `2026-08-07 — Facebook — 3 Dấu Hiệu Đội Sale Đang Rò Lead.md` |
| Biên bản họp | `YYYY-MM-DD — [Loại] — [Đối tượng].md` | `2026-08-07 — Tư Vấn Đầu — Chị Lan (ABC).md` |
| Quyết định | `YYYY-MM-DD — [Nội dung quyết định].md` | `2026-08-07 — Nâng Giá Gói CSKH Lên 4.9 Triệu.md` |
| Dự án | `[YYYY-MM] [Tên chiến dịch].md` | `[2026-09] Ra Mắt Gói Agent CSKH.md` |
| Người | `[Họ Tên] — [Vai trò] (PK<số>).md` | `Nguyễn Thị Lan — Giám Đốc ABC (PK1).md` |
| Mục lục thư mục | `_MOC [Tên thư mục].md` | `_MOC Sales Pipeline & CRM.md` |
| Bản mẫu | Tiền tố `[Mẫu]` | `[Mẫu] Hồ Sơ Khách.md` |

> Dùng bản mẫu bằng cách **copy ra rồi bỏ tiền tố `[Mẫu]`**, đừng sửa trực tiếp file mẫu.

---

## Phần 11 — Lộ trình học viên

> [!note] Vault này đã đi trước một bước
> `/mo-hinh-kinh-doanh` **đã chạy rồi** — toàn bộ `00. Business Context/` đã có nội dung. Việc của ngày 1 không còn là tạo ra nó, mà là **kiểm tra và xác nhận** nó.
> Nếu bạn đang dựng vault cho một doanh nghiệp khác từ đầu, đổi bước 3 thành "chạy `/mo-hinh-kinh-doanh`".

### Ngày 1 (60 phút) — Kiểm tra ngữ cảnh đã có

1. Mở vault bằng Obsidian. Vào [[MOC Tổng — Bản Đồ Vault]] để nhìn toàn cảnh.
2. Đọc [[CLAUDE]] (luật của vault) và file này.
3. Đọc [[Chân Dung Doanh Nghiệp]] — **AI mô tả doanh nghiệp bạn có đúng không?** Sai chỗ nào sửa chỗ đó.
4. Mở [[Hồ Sơ Mô Hình Kinh Doanh]], **kiểm tra lại 6 tham số**. Đặc biệt `chu-ky-ban-ngay: 45` — đây là số AI đoán. Sửa bằng số thật của bạn, rồi đổi `trang-thai` thành `da-dien`.
5. Đọc [[Brand Voice — Giọng Thương Hiệu]] — 4 thuộc tính giọng có đúng là bạn không? Không đúng thì chạy `/brand-voice-guide`.
6. Chạy `/hoan-tat-business-context` — điền 7 mục còn ❓ trong Chân Dung Doanh Nghiệp.

**Xong ngày 1 khi:** [[Hồ Sơ Mô Hình Kinh Doanh]] có `trang-thai: da-dien`, và bạn đọc [[Chân Dung Doanh Nghiệp]] mà không thấy chỗ nào sai.

### Tuần 1 — Biết mình đang yếu chỗ nào

1. Chạy `/chan-doan-nhanh` → bảng điểm 12 bước, chỉ ra 2–3 bước yếu nhất.
2. Chạy `/kiem-tra-cong tất cả` → xem bước nào đã có bằng chứng thật trong vault.
3. **Chốt giá 6 gói** trong [[_MOC Sản Phẩm & Dịch Vụ]] — hiện mọi giá đều mang nhãn "không dùng để báo khách". Kèm theo: **chốt phí vượt hạn mức**, chưa gói nào có.
4. Ghi quyết định giá vào `Decisions/` — theo nguyên tắc 5 mục 5 của [[CLAUDE]].
5. Đọc [[AI-Sale-Assistant]] và **phê duyệt bảng phân quyền** — AI được tự làm gì, phải hỏi gì.
6. Bắt đầu dùng `/ghi-cuoc-gap` sau **mỗi** cuộc gặp khách. Đây là thói quen quan trọng nhất.

**Xong tuần 1 khi:** giá 6 gói đã chốt và có ghi trong `Decisions/`, có bảng điểm 12 bước, và ít nhất 3 hồ sơ khách thật trong `People/`.

### Tháng 1 — Sửa 2–3 bước yếu nhất

Đi theo đúng thứ tự `/chan-doan-nhanh` đề xuất. Tối đa 3 bước một đợt.

Ví dụ nếu Bước 04 (Offer & Giá) và Bước 08 (Bán hàng) yếu:

```
/thiet-ke-offer  →  /pricing-strategy  →  /breakeven-analysis
        ↓
/sales-script  →  /objection-handler  →  /chot-don-qua-zalo
        ↓
/kiem-tra-cong 04     /kiem-tra-cong 08     (xác nhận đã qua cổng)
```

### Khi muốn dựng landing page bán hàng

Đọc lại **Phần 8** và đi đúng thứ tự 9 bước. Đừng nhảy bước.

---

## Phần 12 — Nhịp vận hành

| Nhịp | Việc | Skill |
|---|---|---|
| **Mỗi cuộc gặp khách** | Ghi lại ngay | `/ghi-cuoc-gap` |
| **Cuối ngày** | Dọn `01. Inbox/` về 0 · viết 3–5 dòng vào `Daily/` | — |
| **Hằng tuần** | Chuẩn bị nghị trình họp từ số liệu thật trong vault | `/chuan-bi-hop-tuan` |
| **Theo nhịp đọc số** *(tính từ chu kỳ bán — hiện tại là **hai tuần một lần**)* | Đọc số, tìm nguyên nhân | `/marketing-performance-analysis`, `/marketing-root-cause` |
| **Hằng tháng** | Kế hoạch nội dung tháng sau | `/content-plan-builder` |
| **Hằng quý** | Rà lại 12 bước · cập nhật 6 tham số nếu đã đổi | `/chan-doan-nhanh`, `/retrospective` |
| **Khi đóng dự án** | Rút kinh nghiệm → chuyển sang `05. Archive/` → link kết quả về Area | `/retrospective` |

---

## Phần 13 — Tra cứu nhanh: "tôi muốn… thì gọi gì?"

| Tôi muốn… | Gọi |
|---|---|
| Bắt đầu từ số 0 | `/mo-hinh-kinh-doanh` |
| Biết mình đang yếu chỗ nào | `/chan-doan-nhanh` |
| Không biết dùng skill nào | `/fullstack-marketing-operator` |
| Ghi lại cuộc gặp khách | `/ghi-cuoc-gap` |
| Hiểu khách hàng sâu hơn | `/customer-persona` |
| Biết đối thủ mạnh yếu chỗ nào | `/phan-tich-doi-thu` |
| Đóng gói lại thứ mình bán | `/thiet-ke-offer` |
| Biết bán bao nhiêu thì hoà vốn | `/breakeven-analysis` |
| Đặt giá | `/pricing-strategy` |
| Lên kế hoạch nội dung 1 tháng | `/content-pillar-builder` → `/content-plan-builder` |
| Viết 1 bài blog | `/blog-post` |
| Viết caption | `/caption-writer` |
| Viết kịch bản video | `/video-script` |
| Biết nên chi bao nhiêu quảng cáo | `/ad-spend-calculator` |
| Quảng cáo chạy tệ, không biết vì sao | `/ads-performance-diagnostic` |
| Đội sale chốt kém | `/sales-script` + `/objection-handler` |
| Khách hay từ chối vì giá | `/objection-handler` |
| Chốt đơn qua Zalo | `/chot-don-qua-zalo` |
| Khách mua rồi bỏ đi | `/churn-prevention-playbook` |
| Kéo khách cũ quay lại | `/win-back-campaign` |
| Số liệu xấu nhưng không hiểu vì sao | `/marketing-root-cause` |
| Dựng dashboard chỉ số | `/kpi-dashboard` |
| Chuẩn bị họp tuần | `/chuan-bi-hop-tuan` |
| Viết quy trình để giao việc | `/sop-builder` |
| Dựng landing page bán hàng có thanh toán | Phần 8 — bắt đầu từ `/market-research` |
| Viết copy cho trang trên Ladipage/Wix | `/landing-page-copy` |
| Kiểm tra một bước đã xong chưa | `/kiem-tra-cong <số>` |

---

## Phần 14 — Lỗi hay gặp

| Lỗi | Hậu quả | Cách tránh |
|---|---|---|
| Chạy skill content khi `Brand Voice` còn trống | Content đúng nội dung nhưng sai giọng, đăng lên không giống thương hiệu | Chạy `/brand-voice-guide` trước |
| Để `chu-ky-ban-ngay` là giả định của AI | **Mọi ngưỡng thời gian** trong hệ thống sai theo | Đo từ 5–10 khách gần nhất, sửa lại |
| Đổ hết mọi thứ vào `01. Inbox/` | Vault thành bãi rác, tìm không ra | Dùng bảng "ghi kết quả vào đâu" trong [[CLAUDE]] |
| Nhảy bước trong pipeline landing page | Skill sau không tìm thấy đầu ra của skill trước, lỗi hoặc bịa | Đi đúng 9 bước Phần 8 |
| Chạy pipeline xong không ghi ngược vào vault | Trang lên sóng nhưng vault không biết nó tồn tại | Bảng "ghi ngược" mục 8.2 |
| Chạy `npm install` ở gốc vault | Obsidian đơ | Chỉ chạy trong `output/<slug>/landing-page/` |
| Chạy cả `/thiet-ke-offer` lẫn `/biz-offer-alex-hormozi` | Hai offer khác nhau cho cùng một sản phẩm | Bảng chọn skill mục 7.4 |
| Sửa file `[Mẫu] ...` trực tiếp | Mất bản mẫu cho lần sau | Copy ra rồi bỏ tiền tố `[Mẫu]` |
| Xoá note đã xong | Mất lịch sử, mất bài học | Chuyển sang `05. Archive/` |
| Sửa lẻ một ngưỡng thời gian thấy vô lý | Hệ thống mất tính nhất quán | Sửa `chu-ky-ban-ngay`, để hệ thống tự tính lại |

---

## Phần 15 — Câu hỏi thường gặp

**Hỏi: Tôi không biết dùng Obsidian, có sao không?**
Không sao. Obsidian chỉ là trình đọc/ghi file văn bản. Ba thao tác đủ dùng: mở file, gõ `[[` để link sang note khác, `Ctrl/Cmd + O` để tìm nhanh.

**Hỏi: Vault này dùng cho mấy công ty?**
**Đúng một công ty.** Mọi nội dung đều thuộc về một doanh nghiệp duy nhất. Không tạo thư mục công ty con. Một công ty được phép có nhiều dòng sản phẩm và nhiều phân khúc — mỗi thứ là một file riêng trong `00. Business Context/`.

**Hỏi: Skill viết bằng tiếng Anh, kết quả có ra tiếng Anh không?**
Không. File skill tiếng Anh chỉ là *hướng dẫn cho AI*. Đầu ra **luôn là tiếng Việt**. Nếu một skill xuất tiếng Anh, đó là lỗi — nhắc AI đọc lại mục 0 của [[CLAUDE]].

**Hỏi: AI hỏi tôi một câu mà thông tin đó đã có trong vault rồi?**
Nhắc nó đọc `00. Business Context/`. Vài skill nhập từ thư viện nước ngoài tìm file kiểu `.agents/product-marketing.md` — vault này không dùng đường dẫn đó. Khi gặp, AI phải đọc thay bằng `Chân Dung Doanh Nghiệp.md` + `Business Model Canvas` và coi là tương đương.

**Hỏi: Tôi lỡ xoá một note?**
Nếu vault nằm trong git, khôi phục được. Nếu không, kiểm tra thùng rác `.trash/` của Obsidian. Đây là lý do có nguyên tắc **"không xoá, chỉ chuyển sang Archive"**.

**Hỏi: Vault chạy chậm, AI chọn sai skill?**
Bạn đang có 111 skill, vượt ngưỡng khuyến nghị (dưới 60). Xem mục 7.5 để biết cách tắt bớt.

**Hỏi: Làm sao biết một bước đã thật sự xong?**
`/kiem-tra-cong <số bước>`. Skill quét vault tìm **bằng chứng thật** (file nào tồn tại, có nội dung gì) thay vì để bạn tự đánh giá.

**Hỏi: Lưu API key ở đâu?**
File `.env` ở gốc vault (đã có trong `.gitignore`). Mỗi dòng một biến: `APIFY_TOKEN=...`. Với mã trong `output/`, dùng `.env.local` của project đó. **Không dán key vào skill, note, hay bất kỳ file nào khác.**

---

## 🔗 Kết nối với

- [[MOC Tổng — Bản Đồ Vault]] — **cửa vào toàn vault**, bắt đầu ở đây khi không biết bắt đầu ở đâu
- [[CLAUDE]] — luật bắt buộc của vault, AI đọc trước tiên
- [[Vault SME — Hướng Dẫn]] — bản gốc về kiến trúc PARA + AI Brain
- [[Hồ Sơ Mô Hình Kinh Doanh]] — 6 tham số điều khiển toàn hệ thống
- [[Chân Dung Doanh Nghiệp]] · [[Brand Voice — Giọng Thương Hiệu]] · [[Định Vị Thương Hiệu]] · [[AI-Sale-Assistant]]
- [[_MOC Sản Phẩm & Dịch Vụ]] — 6 gói và giá
- [[_MOC 03. Areas]] · [[_MOC 04. Resources]] · [[_MOC Frameworks]] — bảng tra 12 bước
- [[Business Model Canvas — Rocket Agent]] — 9 ô mô hình kinh doanh
- [[_MHKD Rocket Agent — Tổng Quan]] — chi tiết từng phân khúc và giá trị cốt lõi
- [[Đánh Giá Mô Hình Kinh Doanh — Rocket Agent]] — mâu thuẫn và rủi ro cần sửa
- [[_MOC 00. Business Context]] — mục lục thư mục ngữ cảnh
- [[_MOC Landing Page & Thanh Toán]] — tài liệu kỹ thuật pipeline landing page
- [[_MOC Sales Pipeline & CRM]] — mục lục pipeline bán hàng
