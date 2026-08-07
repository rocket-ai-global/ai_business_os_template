---
tags: [guide, dao-tao, skill]
type: huong-dan
created: 2026-08-07
doi-tuong: hoc-vien
---

# Hướng Dẫn Sử Dụng Bộ Skill — Dành Cho Học Viên

> Vault này có **111 skill**. Tài liệu này giải thích: mỗi nhóm skill giải quyết chuyện gì trong kinh doanh, khi nào gọi, cần chuẩn bị gì, và nhận lại được gì.
> Đọc kèm: [[Vault SME — Hướng Dẫn]] (kiến trúc thư mục) và [[CLAUDE]] (quy ước bắt buộc).

---

## Phần 0 — Đọc 5 phút này trước, đừng bỏ qua

Học viên hay mắc cùng một lỗi: mở vault lên và gõ ngay `/blog-post`. Kết quả ra một bài viết chung chung, đọc như của bất kỳ công ty nào. Rồi kết luận "AI viết dở".

AI không dở. Nó **chưa biết bạn là ai**.

### Ba điều quyết định chất lượng đầu ra

**1. Skill đọc `00. Business Context/` trước khi làm bất cứ việc gì.**

Đây là bộ não. Mọi skill đều mở thư mục này ra đọc trước: bạn bán gì, cho ai, giọng nói thế nào, giá bao nhiêu. Thư mục này trống thì skill phải đoán — và nó sẽ đoán ra thứ nhạt nhẽo.

| File | Skill đọc để làm gì |
|---|---|
| `Hồ Sơ Mô Hình Kinh Doanh.md` | Lấy 6 tham số điều khiển toàn hệ thống |
| `Chân Dung Doanh Nghiệp.md` | Biết định vị, khách hàng lý tưởng |
| `Brand Voice — Giọng Thương Hiệu.md` | Viết đúng giọng, dùng đúng từ |
| `Business Model Canvas — [Tên].md` | Hiểu mô hình 9 ô |
| `MHKD/Phân Khúc Khách Hàng/PK*.md` | Biết đang viết cho nhóm khách nào |
| `Sản Phẩm & Dịch Vụ/` | Lấy giá, tính năng, USP từng gói |

**Việc đầu tiên của mọi học viên: chạy `/mo-hinh-kinh-doanh`, rồi `/hoan-tat-business-context`.** Chưa làm hai bước này thì mọi skill khác chỉ chạy được 40% công suất.

**2. Sáu tham số điều khiển mọi con số thời gian.**

Hệ thống này **không có ngưỡng cố định nào**. Không có "gọi lại sau 3 ngày", không có "báo cáo hằng tuần". Tất cả tính ra từ `chu-ky-ban-ngay` trong `Hồ Sơ Mô Hình Kinh Doanh.md`:

| Việc | Công thức |
|---|---|
| Giữ lead tối đa trước khi trả về nhóm chung | 1,5 × chu kỳ bán |
| Thời hạn chạm lead nóng | 15 phút nếu chu kỳ < 30 ngày · 4 giờ nếu ≥ 30 ngày |
| Nhắc lại sau khi gửi báo giá | 5% · 15% · 30% chu kỳ bán |
| Nhịp đọc số | < 30 ngày: tuần · 30–90 ngày: hai tuần · > 90 ngày: tháng |

Sáu tham số đó là: `loai-san-pham`, `chu-ky-ban-ngay`, `nguoi-mua-la-nguoi-dung`, `mua-vu`, `so-huu-diem-cham`, `mo-hinh-mua-lai`.

Điền sai một tham số ở đây thì hàng chục khuyến nghị phía sau sai theo. Đây là lý do tại sao `/mo-hinh-kinh-doanh` phải chạy đầu tiên.

**3. Không ghi vào vault thì coi như chưa làm.**

Mỗi skill kết thúc bằng việc ghi ra một file `.md` trong vault, và báo lại đường dẫn. Kết quả chỉ hiện trong khung chat sẽ mất khi đóng phiên. Quan trọng hơn: skill sau đọc file skill trước tạo ra. Không ghi thì chuỗi đứt.

Bảng ghi kết quả đầy đủ nằm ở mục 3 của [[CLAUDE]]. Vài chỗ hay dùng nhất:

| Loại kết quả | Ghi vào |
|---|---|
| Content đã viết | `03. Areas/Brand & Content/Content Đã Đăng/` |
| Số liệu, báo cáo | `03. Areas/Analytics & Reporting/` |
| Trạng thái deal | `03. Areas/Sales Pipeline & CRM/` |
| Khách, lead (từng người) | `People/` |
| Biên bản gặp khách | `Meetings/` |
| Quyết định giá, ngân sách | `Decisions/` — **cần chủ doanh nghiệp xác nhận trước** |
| Nghiên cứu đối thủ | `04. Resources/Market & Competitor Research/` |

---

## Phần 1 — Ba cách gọi skill

**Cách 1 — Gọi đích danh.** Gõ dấu gạch chéo rồi tên skill:

```
/thiet-ke-offer
/phan-tich-doi-thu
/kiem-tra-cong 04
```

**Cách 2 — Mô tả việc bằng tiếng Việt.** Không cần nhớ tên skill. Cứ nói:

```
Tôi muốn biết bán bao nhiêu đơn một tháng thì hoà vốn
Viết giúp tôi caption cho bài đăng Facebook về gói mới
Khách hỏi giá xong biến mất, xử lý thế nào?
```

Claude tự chọn skill phù hợp. Đây là cách khuyến khích cho học viên mới.

**Cách 3 — Nhờ điều phối.** Khi việc dính nhiều khâu và bạn không biết bắt đầu từ đâu:

```
/fullstack-marketing-operator
```

Skill này không tự làm — nó chẩn đoán, chọn chuỗi skill đúng thứ tự, và chỉ đường.

> [!tip] Mẹo cho học viên
> Không chắc thì mô tả bằng lời. Chỉ gõ `/tên-skill` khi bạn đã biết chính xác mình cần gì. Gõ sai tên skill còn tệ hơn mô tả bằng lời, vì nó chạy đúng một skill không phù hợp thay vì chọn đúng.

---

## Phần 2 — Bản đồ tổng: Khung Vận Hành A–Z 12 bước

Toàn bộ 111 skill xếp quanh một khung 12 bước. Hiểu khung này là hiểu 80% hệ thống.

Nguyên tắc xương sống: **triệu chứng hiện ở bước sau, nguyên nhân thường nằm ở bước trước.**

| Bước | Tên | Trả lời câu hỏi | Nhóm skill chính |
|:--:|---|---|---|
| 01 | Nền Móng | Ai chốt quyết định cuối? Vault đã chạy chưa? | 01 Chiến Lược · 11 Vận Hành |
| 02 | Định Vị | Bán gì, cho ai, khác đối thủ chỗ nào? | 01 Chiến Lược · 02 Thương Hiệu |
| 03 | Nghiên Cứu | Đối thủ mạnh yếu ở đâu? Khách thật sự muốn gì? | 01 Chiến Lược · 04 SEO |
| 04 | Offer & Giá | Bán bao nhiêu thì hoà vốn? Gói nào, giá nào? | 07 Bán Hàng · 13 Tài Chính |
| 05 | Phễu | Từ người lạ tới khách mua đi qua những bước nào? | 07 Bán Hàng |
| 06 | Nội Dung | Đăng gì, ở đâu, bao lâu một lần? | 03 Nội Dung · 04 Mạng Xã Hội |
| 07 | Quảng Cáo | Chi bao nhiêu? Một khách mới tốn bao nhiêu? Dừng khi nào? | 05 Quảng Cáo · 14 Pháp Lý |
| 08 | Bán Hàng | Người mới vào mất bao lâu để chốt đơn đầu? | 07 Bán Hàng · 06 Email |
| 09 | Giao Hàng | Người giỏi nhất nghỉ một tuần, chất lượng có tụt không? | 11 Vận Hành · 12 Nhân Sự |
| 10 | Giữ Khách | Bao nhiêu phần trăm khách quay lại? Rời đi vì sao? | 08 Chăm Sóc · 06 Email |
| 11 | Đo Lường | Tháng trước tăng hay giảm, và **vì sao**? | 15 Dữ Liệu |
| 12 | Cải Tiến | Ba tháng qua có quy trình nào mới được viết ra không? | 11 Vận Hành |

### Hai skill điều hướng bạn sẽ dùng liên tục

**`/chan-doan-nhanh`** — 12 câu hỏi, chấm điểm 12 bước, chỉ ra **2–3 bước yếu nhất nên làm trước**. Dành cho doanh nghiệp đã chạy từ 2 năm trở lên. Không bắt làm lại từ Bước 01.

**`/kiem-tra-cong <số bước>`** — quét vault bằng bằng chứng thật, chấm xem bước đó đã qua cổng "Xong" chưa. Nó **không hỏi bạn đã làm chưa — nó đi đọc file**. Ví dụ `/kiem-tra-cong 02` sẽ đếm số từ trong Chân Dung Doanh Nghiệp, đếm mục trong Brand Voice, kiểm 9 ô Business Model Canvas.

> Chạy `/kiem-tra-cong` trước khi chuyển sang bước sau. Một dấu ❌ là chưa qua cổng.

### Đọc ngược từ triệu chứng

Bảng này đáng in ra dán lên tường:

| Bạn đang thấy | Bước hay hỏng thật sự | Skill nên gọi |
|---|---|---|
| Quảng cáo tốn tiền không ra đơn | 04 (offer) hoặc 05 (phễu) — hiếm khi là 07 | `/thiet-ke-offer` · `/sales-funnel-builder` |
| Content viết ra không ai tương tác | 02 (định vị) — không phải 06 | `/brand-positioning-builder` |
| Khách hỏi giá xong biến mất | 04 (giá lệch giá trị cảm nhận) hoặc 08 (không theo đuôi) | `/pricing-strategy` · `/chot-don-qua-zalo` |
| Đơn về không đều | 05 (phễu đứt) hoặc 06 (đăng bài không đều) | `/conversion-funnel-analysis` · `/content-plan-builder` |
| Tuyển sale mãi không được người tốt | 08 (chưa có kịch bản để người mới đọc) | `/sales-script` · `/objection-handler` |
| Tôi phải làm mọi thứ | 01 (chưa phân quyền) + 12 (chưa có quy trình) | `/delegation-framework` · `/sop-builder` |
| Doanh thu ổn nhưng không có lãi | 04 (chưa tính biên từng dòng sản phẩm) | `/unit-economics` · `/breakeven-analysis` |
| Khách mua một lần rồi thôi | 10 (chưa có cơ chế giữ) hoặc 09 (giao hàng chưa đủ tốt) | `/churn-prevention-playbook` · `/onboarding-flow` |

---

## Phần 3 — Chi tiết từng nhóm skill

97 skill tư vấn và vận hành chia thành 14 nhóm. Mỗi nhóm dưới đây có: giá trị nhóm mang lại, khi nào dùng, bảng từng skill, combo thường chạy, và lỗi hay gặp.

> Ký hiệu trong bảng: cột **Cần có trước** là thứ bạn phải chuẩn bị hoặc đã chạy — thiếu nó thì skill chạy được nhưng ra kết quả chung chung.

---

### Nhóm 01 — Chiến Lược & Điều Hành (9 skill)

**Giá trị:** đây là nhóm quyết định chất lượng của 102 skill còn lại. Nó nạp bộ não cho hệ thống.

**Khi nào dùng:** buổi đầu tiên mở vault. Và mỗi quý một lần khi rà lại định vị.

| Skill | Giải quyết chuyện gì | Cần có trước | Nhận được gì |
|---|---|---|---|
| `/mo-hinh-kinh-doanh` | Phỏng vấn đủ 9 ô mô hình kinh doanh rồi tự sinh toàn bộ `00. Business Context/` | Không cần gì — chạy đầu tiên | Business Model Canvas + bản vẽ trực quan + file từng phân khúc + 6 tham số |
| `/hoan-tat-business-context` | Quét xem còn thiếu hồ sơ nào, hỏi để điền nốt | Đã chạy `/mo-hinh-kinh-doanh` | Chân Dung Doanh Nghiệp, Brand Voice, Chân Dung CEO, hồ sơ sản phẩm |
| `/chan-doan-nhanh` | 12 câu hỏi → chấm điểm 12 bước → chỉ 2–3 bước yếu nhất | Doanh nghiệp đã chạy ≥ 2 năm | Bảng điểm + thứ tự làm khoảng 3 tuần |
| `/nghien-cuu-thi-truong` | Đo cầu thật, khả năng chi trả, độ phù hợp kênh cho một ngách | Có ý tưởng ngách cụ thể | Điểm ngách 100 + khuyến nghị **làm hay không làm** |
| `/phan-tich-doi-thu` | Phân tích đối thủ chỉ bằng dữ liệu công khai, không cần công cụ trả phí | Tên 3–5 đối thủ | Hồ sơ từng đối thủ + chấm điểm offer của họ |
| `/swot-analysis` | SWOT có sắp thứ tự ưu tiên, đối chiếu chéo 4 ô ra hành động | Business Context đã điền | Bảng SWOT + hành động chiến lược cụ thể |
| `/customer-persona` | Chân dung khách: nhân khẩu, tâm lý, hành vi mua, cách họ muốn được nói chuyện | Phân khúc khách hàng `PK*.md` | Chân dung chi tiết dùng cho content và ads |
| `/decision-matrix` | Ma trận quyết định có trọng số — tách cảm tính khỏi lựa chọn | Danh sách phương án | Bảng chấm điểm + khuyến nghị |
| `/fullstack-marketing-operator` | Điều phối: chẩn đoán → chọn chuỗi skill → sắp thứ tự → điểm duyệt | Việc dính nhiều khâu | Bản đồ skill theo trình tự + bảng bàn giao |

**Combo chuẩn cho buổi đầu tiên:**
```
/mo-hinh-kinh-doanh  →  /hoan-tat-business-context  →  /kiem-tra-cong 02
```

**Combo cho doanh nghiệp đã chạy nhiều năm:**
```
/chan-doan-nhanh  →  làm 2–3 bước yếu nhất  →  /kiem-tra-cong <bước đó>
```

**Lỗi hay gặp:** bỏ qua `/mo-hinh-kinh-doanh` vì nghĩ "tôi biết rõ mô hình của tôi rồi". Bạn biết, nhưng **AI chưa biết**. Buổi phỏng vấn này mất 45–90 phút và tiết kiệm hàng chục giờ sửa đầu ra nhạt về sau.

> [!warning] Một điểm cần lưu ý về `/fullstack-marketing-operator`
> Bản đồ định tuyến bên trong skill này còn trỏ tới vài tên skill không tồn tại trong vault (`marketing-research`, `marketing-strategy-planner`, `campaign-planner`, `marketing-workflow-builder`). Khi gặp, hãy thay bằng skill tương đương đang có: `/nghien-cuu-thi-truong`, `/ads-strategy-planner`, `/content-plan-builder`, `/sop-builder`.

---

### Nhóm 02 — Thương Hiệu & Thiết Kế (2 skill)

**Giá trị:** làm cho mọi thứ viết ra nghe như cùng một người. Đây là nhóm nhỏ nhất nhưng ảnh hưởng tới toàn bộ nhóm 03, 05, 06.

**Khi nào dùng:** Bước 02 — ngay sau khi có mô hình kinh doanh, trước khi viết chữ nào ra ngoài.

| Skill | Giải quyết chuyện gì | Cần có trước | Nhận được gì |
|---|---|---|---|
| `/brand-positioning-builder` | Khách ưu tiên, bối cảnh cạnh tranh, điểm khác biệt, lời hứa, lý do tin tưởng | Có nghiên cứu đối thủ càng tốt | Nền tảng định vị + nền tảng thông điệp |
| `/brand-voice-guide` | Chốt xưng hô, 4 thuộc tính giọng, từ nên dùng / từ cấm, 10 quy tắc văn phong, giọng riêng từng kênh (Zalo, inbox, TikTok, email, landing page, chatbot) | Định vị đã rõ | `Brand Voice — Giọng Thương Hiệu.md` — file mà **mọi skill viết nội dung sau này đều đọc** |

**Vì sao đáng làm:** `/kiem-tra-cong 02` chỉ cho qua cổng khi Brand Voice có **≥10 từ nên dùng, ≥10 từ tránh, ≥3 câu mẫu**. Đó không phải hình thức — đó là thứ mọi skill viết lách đọc vào.

**Lỗi hay gặp:** viết Brand Voice kiểu "chuyên nghiệp, thân thiện, uy tín". Ba từ này đúng với mọi công ty trên đời nên vô dụng. Phải cụ thể: *"gọi khách là anh/chị, không dùng 'quý khách'. Không bao giờ nói 'giải pháp toàn diện'. Câu dưới 20 chữ."*

---

### Nhóm 03 — Nội Dung & Sáng Tạo (10 skill)

**Giá trị:** biến định vị thành chữ đăng được. Nhóm này có nhiều skill nhất sau bán hàng vì nội dung là việc lặp lại hằng ngày.

**Khi nào dùng:** Bước 06. Nhưng chỉ sau khi Bước 02 đã xong — content dở gần như luôn là bệnh của định vị, không phải bệnh của người viết.

| Skill | Giải quyết chuyện gì | Cần có trước | Nhận được gì |
|---|---|---|---|
| `/content-pillar-builder` | Biến mục tiêu kinh doanh thành 3–5 trụ cột nội dung có vai trò và tỷ trọng | Định vị + hành trình mua | Hệ trụ cột + chỉ số cho từng trụ |
| `/content-ideation` | Ngân hàng ý tưởng bám trụ cột, insight, mục tiêu chuyển đổi | Đã có trụ cột | Danh sách ý tưởng đã sàng lọc |
| `/content-plan-builder` | Biến trụ cột + ý tưởng thành kế hoạch đa kênh có người thực hiện | Trụ cột + ngân hàng ý tưởng | Lịch nội dung có nhịp chiến dịch và tiêu chí đo |
| `/content-copywriter` | Viết theo mục tiêu, nấc nhận thức, giọng thương hiệu, bằng chứng | Brand Voice | Bản nội dung + bản rà soát |
| `/blog-post` | Bài blog dài chuẩn SEO — **duyệt dàn ý trước rồi mới viết** | Từ khoá mục tiêu | Bài + thẻ mô tả + gợi ý liên kết nội bộ + brief ảnh |
| `/caption-writer` | Caption tối ưu theo nền tảng, kèm CTA, hashtag, giới hạn ký tự | Nội dung gốc hoặc ý tưởng | Caption cho Facebook, Instagram, TikTok, LinkedIn, X |
| `/hook-generator` | Câu mở đầu chặn ngón tay lướt | Chủ đề bài | Nhiều phương án mở bài để chọn |
| `/video-script` | Kịch bản quay được ngay: câu móc, phân đoạn, chữ trên màn hình | Chủ đề + thời lượng | Kịch bản + danh sách cảnh cần quay |
| `/landing-page-copy` | Nội dung landing page: mở, lợi ích, bằng chứng, CTA | Offer đã chốt | Bản copy để **người khác dựng trang** |
| `/content-repurpose` | Một nội dung gốc → nhiều định dạng sẵn đăng | Một bài blog / bản ghi / kịch bản | Bài mạng xã hội, email, thread, kịch bản video ngắn |

**Combo chuẩn — dựng hệ nội dung từ đầu:**
```
/content-pillar-builder  →  /content-ideation  →  /content-plan-builder
     ↓ (mỗi bài)
/hook-generator  →  /content-copywriter (hoặc /blog-post, /video-script)  →  /caption-writer
     ↓ (sau khi đăng)
/content-repurpose
```

**Lỗi hay gặp:**
- Nhảy thẳng vào `/blog-post` mà chưa có trụ cột → viết 20 bài không liên quan gì nhau, không xây được thẩm quyền chủ đề nào.
- Quên `/content-repurpose`. Một bài blog tốt nên đẻ ra ít nhất 5 bài đăng, 1 email, 1 kịch bản video ngắn. Bỏ bước này là bỏ 80% giá trị đã bỏ công làm ra.

---

### Nhóm 04 — Mạng Xã Hội & SEO (2 skill)

**Giá trị:** trả lời "đăng lúc nào" và "đối thủ đang thắng mình ở từ khoá nào".

| Skill | Giải quyết chuyện gì | Cần có trước | Nhận được gì |
|---|---|---|---|
| `/social-media-calendar` | Lịch đăng riêng từng nền tảng: chủ đề theo ngày, loại nội dung, khung giờ | Trụ cột nội dung | Lịch tuần hoặc tháng |
| `/seo-competitor-analysis` | Từ khoá trùng lặp, khoảng trống nội dung, backlink, so sánh thứ hạng | Danh sách đối thủ + website của bạn | Bảng so sánh + danh sách khoảng trống nên đánh |

**Lưu ý về mùa vụ:** nếu `mua-vu: co-mua` trong Hồ Sơ Mô Hình Kinh Doanh, `/kiem-tra-cong 06` yêu cầu lịch nội dung phải là **12 tháng**, không phải lịch 30 ngày lặp lại. Ngành có mùa mà dùng lịch lặp là bỏ lỡ toàn bộ cao điểm.

---

### Nhóm 05 — Quảng Cáo Trả Phí (11 skill)

**Giá trị:** nhóm này tiêu tiền thật của bạn mỗi ngày. Cũng là nhóm dễ đốt tiền nhất nếu chạy sai thứ tự.

**Khi nào dùng:** Bước 07. **Chỉ sau khi Bước 04 (offer, giá, hoà vốn) đã xong.** Chưa biết hoà vốn mà chạy quảng cáo là đang lỗ mà không biết.

| Skill | Giải quyết chuyện gì | Cần có trước | Nhận được gì |
|---|---|---|---|
| `/ads-strategy-planner` | Vai trò quảng cáo trong chiến dịch, cấu trúc phễu, phân bổ ngân sách, nhóm đối tượng | Offer + phễu đã có | Chiến lược + nguyên tắc ra quyết định |
| `/ad-spend-calculator` | Từ mục tiêu doanh thu ngược ra ngân sách phải chi | Tỷ lệ chuyển đổi + chi phí mục tiêu mỗi khách | Con số ngân sách cụ thể |
| `/media-buy-plan` | Phân bổ ngân sách đa kênh, ROAS kỳ vọng, lộ trình thử nghiệm | Nhiều kênh đang chạy | Kế hoạch phân bổ + lộ trình |
| `/ads-copywriting` | Bộ nội dung quảng cáo theo tầng phễu, insight, bằng chứng | Offer + Brand Voice | Nhiều biến thể + giả thuyết thử nghiệm |
| `/facebook-ad-campaign` | Chiến dịch Meta: nhắm đối tượng, brief creative, ngân sách, thử nghiệm | Chiến lược ads | Cấu trúc chiến dịch sẵn dựng |
| `/google-ads-campaign` | Chiến dịch tìm kiếm: nhóm từ khoá, câu chữ, landing page, đấu giá | Từ khoá + landing page | Cấu trúc chiến dịch tìm kiếm |
| `/retargeting-strategy` | Chia nhóm người đã vào web, thông điệp theo tầng phễu, giới hạn tần suất | Tracking đã cài | Chiến lược tiếp thị lại |
| `/ads-testing-designer` | Ma trận thử nghiệm có giả thuyết, biến kiểm soát, ngưỡng dữ liệu | Chiến dịch đang chạy | Ma trận thử nghiệm + quy tắc quyết định |
| `/ads-performance-diagnostic` | Chẩn đoán điểm nghẽn từ phân phối tới doanh thu, tách triệu chứng khỏi nguyên nhân | Số liệu chiến dịch thật | Danh sách nguyên nhân đã ưu tiên |
| `/tripwire-offer` | Offer mồi giá thấp biến người quan tâm thành người **đã từng trả tiền** | Gói chính đã có | Offer mồi + lộ trình bán lên gói cao |
| `/sales-page` | Trang bán hàng dài theo khung Vấn đề – Khoét sâu – Giải pháp | Offer đã chốt | Copy trang bán hàng dài |

**Combo chuẩn — trước khi bật quảng cáo đồng nào:**
```
/breakeven-analysis  →  /unit-economics  →  /ad-spend-calculator
     ↓ biết được chi phí tối đa mỗi khách
/ads-strategy-planner  →  /ads-copywriting  →  /facebook-ad-campaign
     ↓ sau 1–2 tuần chạy
/ads-performance-diagnostic  →  /ads-testing-designer
```

**Hai thứ `/kiem-tra-cong 07` bắt buộc phải có mới cho qua cổng:**
1. **Ngưỡng dừng viết sẵn** — con số cụ thể, không phải "thấy tệ thì tắt".
2. **Chi phí tối đa mỗi khách (CPA trần)** — con số cụ thể.

Chưa có hai con số này thì đừng bật quảng cáo. Đây là cái van an toàn duy nhất.

**Lỗi hay gặp:** thấy quảng cáo không ra đơn thì đổ tiền thêm hoặc đổi creative. Trong đa số trường hợp, gốc nằm ở Bước 04 (offer không ai muốn) hoặc Bước 05 (phễu đứt), không phải Bước 07. Chạy `/ads-performance-diagnostic` trước khi đổi bất cứ thứ gì — nó tách triệu chứng khỏi nguyên nhân.

---

### Nhóm 06 — Email & Tự Động Hoá (5 skill)

**Giá trị:** làm việc chăm sóc khách chạy được khi bạn đang ngủ.

**Khi nào dùng:** Bước 08 và Bước 10.

| Skill | Giải quyết chuyện gì | Cần có trước | Nhận được gì |
|---|---|---|---|
| `/email-sequence` | Chuỗi email tự động: khoảng cách, điều kiện kích hoạt, tiêu đề A/B | Danh sách email + offer | Chuỗi hoàn chỉnh + ghi chú cài đặt từng nền tảng |
| `/win-back-campaign` | Kéo lại khách đã rời hoặc lâu không mua | Danh sách khách cũ | Chuỗi email + tin nhắn + chiến lược ưu đãi |
| `/referral-program` | Khách giới thiệu khách: bậc thưởng, cơ chế theo dõi, thông điệp | Có khách hài lòng | Chương trình giới thiệu hoàn chỉnh |
| `/loyalty-program` | Hạng thành viên, quy tắc tích điểm, đổi thưởng | Mô hình mua lại nhiều lần | Chương trình + thông điệp ra mắt |
| `/testimonial-collector` | Hệ thu thập chứng thực: email xin nhận xét, chuỗi nhắc, biểu mẫu | Khách đã dùng sản phẩm | Hệ thống thu + hướng dẫn đặt ở đâu |

**Lưu ý quan trọng về khoảng cách email:** skill sẽ tính khoảng cách từ `chu-ky-ban-ngay`, không dùng "ngày 1, ngày 3, ngày 7" mặc định. Chu kỳ bán 90 ngày mà nhắc lại vào ngày 3 là làm phiền; chu kỳ 10 ngày mà nhắc vào ngày 14 là mất khách.

**`/testimonial-collector` bị đánh giá thấp nhất trong nhóm này.** `/kiem-tra-cong 10` yêu cầu **≥5 chứng thực thật** mới qua cổng. Chứng thực là nguyên liệu đầu vào của gần như mọi skill bán hàng và quảng cáo — không có nó thì mọi trang bán hàng đều thiếu phần nặng ký nhất.

---

### Nhóm 07 — Bán Hàng & Phễu (21 skill)

**Giá trị:** nhóm lớn nhất, vì đây là nơi tiền đổi chủ. Chia làm bốn cụm nhỏ.

#### Cụm A — Thiết kế cái bạn bán (Bước 04)

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/thiet-ke-offer` | Xếp chồng giá trị, bonus, cam kết, cấp thiết, đặt tên gói, cấu trúc thanh toán | Offer hoàn chỉnh — **dùng khi bán qua tư vấn, báo giá** |
| `/pricing-strategy` | Định vị giá trên thị trường, giá trị cảm nhận, cách thử độ nhạy giá | Chiến lược giá |
| `/bundle-creator` | Combo sản phẩm + giá + biên lợi nhuận + câu chữ quảng bá | Combo tăng giá trị đơn hàng |
| `/service-guarantee` | Cam kết dịch vụ có điều khoản, loại trừ, quy trình bồi hoàn | Bản cam kết hạ rủi ro cảm nhận |
| `/offer-message-audit` | Chấm độ rõ, phù hợp, khác biệt, đáng tin của offer **trước khi** triển khai | Bản rà soát + chỗ cần sửa |

#### Cụm B — Đường đi từ người lạ tới khách (Bước 05)

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/customer-journey-map` | Hành trình từ lúc chưa biết tới lúc giới thiệu cho người khác | Bản đồ điểm chạm, cảm xúc, chỗ rơi rớt |
| `/sales-funnel-builder` | Các giai đoạn, điểm chuyển đổi, nội dung tương ứng | Sơ đồ phễu hoàn chỉnh |
| `/lead-magnet` | Mồi thu lead (checklist, bảng tra, cẩm nang) + landing page quảng bá | Mồi + copy trang |
| `/conversion-system-optimizer` | Chẩn đoán landing page, form, CTA, luồng mua, điểm bàn giao sang sale | Danh sách điểm nghẽn đã ưu tiên |

#### Cụm C — Chốt đơn (Bước 08)

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/discovery-call-script` | Buổi tư vấn đầu tiên: sàng lọc, khai thác điểm đau, chốt bước tiếp | Kịch bản chuẩn |
| `/sales-script` | Kịch bản gọi điện, video call, tin nhắn | Câu hỏi khai thác + mạch chào hàng + kỹ thuật chốt |
| `/chot-don-qua-zalo` | Kịch bản Zalo cho thị trường Việt Nam: mở lời, khai thác, báo giá, xử lý im lặng | Kịch bản + nhịp nhắc + quy tắc không làm phiền |
| `/chot-don-qua-inbox` | Kịch bản inbox Facebook, Instagram, TikTok Shop | Kịch bản + quy tắc tốc độ phản hồi + bàn giao ca trực |
| `/objection-handler` | Sổ tay xử lý từ chối theo nhóm phản đối | **≥10 từ chối có câu trả lời** (yêu cầu của cổng Bước 08) |
| `/sales-battlecard` | Bảng đấu khi cạnh tranh trực tiếp với đối thủ cụ thể | So sánh + câu trả lời + bài học thắng thua |
| `/proposal-writer` | Đề xuất dự án chỉn chu cho khách lớn | Tài liệu có tóm tắt điều hành, vấn đề, giải pháp |
| `/webinar-sales-script` | Kịch bản webinar bán: phần dạy, đoạn chuyển, phần chào bán | Kịch bản chốt đơn ngay trong buổi |

#### Cụm D — Vận hành đội bán hàng

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/ghi-cuoc-gap` | **Ghi một lần, tự cập nhật bốn chỗ** — kể lại bằng lời tự nhiên | Biên bản + hồ sơ khách + trạng thái pipeline + câu khách nói |
| `/phan-bo-va-cham-diem-lead` | Chấm điểm lead nóng lạnh, luật chia lead, thời hạn liên hệ, chống tranh khách | Quy trình phân bổ |
| `/quan-ly-doi-sale` | Chỉ số từng người, nhịp họp ngày/tuần, chấm chất lượng cuộc gọi, kèm người mới | Cơ chế quản lý đội |
| `/win-loss-analysis` | Vì sao thương vụ chốt được hoặc mất | Bộ câu hỏi phỏng vấn + quy luật + kế hoạch hành động |

**`/ghi-cuoc-gap` là skill quan trọng nhất của cả vault đối với người dùng hằng ngày.** Lý do: ma sát ghi chép là nguyên nhân số một khiến hệ thống chết. Sau mỗi cuộc gọi khách, thay vì gõ bốn chỗ (biên bản, hồ sơ khách, pipeline, thư viện câu nói), bạn chỉ cần kể lại:

```
/ghi-cuoc-gap
Vừa gọi cho chị Lan bên công ty Minh Phát. Chị quan tâm gói Pro
nhưng lăn tăn giá, nói "đắt hơn bên kia 30%". Hẹn gửi báo giá
trong tuần này.
```

Skill tự tạo đủ bốn thứ. **Dạy học viên dùng skill này ngay buổi đầu.** Nếu chỉ dạy được một skill duy nhất, dạy skill này.

**Combo chuẩn — dựng hệ bán hàng từ đầu:**
```
/thiet-ke-offer  →  /offer-message-audit  →  /pricing-strategy
     ↓
/customer-journey-map  →  /sales-funnel-builder  →  /lead-magnet
     ↓
/sales-script  →  /objection-handler  →  /chot-don-qua-zalo (hoặc /chot-don-qua-inbox)
     ↓ vận hành hằng ngày
/ghi-cuoc-gap  →  /phan-bo-va-cham-diem-lead  →  /win-loss-analysis
```

**Lỗi hay gặp:** dùng `/thiet-ke-offer` và `/biz-offer-alex-hormozi` lẫn lộn. Xem bảng phân biệt ở Phần 5.

---

### Nhóm 08 — Chăm Sóc & Giữ Khách (8 skill)

**Giá trị:** giữ một khách cũ rẻ hơn nhiều lần kiếm một khách mới. Nhóm này bị bỏ quên nhiều nhất và cũng trả lãi cao nhất.

**Khi nào dùng:** Bước 09 và 10.

| Skill | Giải quyết chuyện gì | Cần có trước | Nhận được gì |
|---|---|---|---|
| `/onboarding-flow` | Bước chào mừng, mốc kích hoạt, điểm kiểm tra thành công | Sản phẩm đã bán được | Luồng đón khách mới |
| `/customer-success-playbook` | Giai đoạn vòng đời, nhịp chạm, nhận diện cơ hội bán thêm | Có khách đang dùng | Sổ tay chăm sóc sau bán |
| `/customer-health-score` | Chỉ số tương tác, dấu hiệu rủi ro, ngưỡng kích hoạt can thiệp | Dữ liệu sử dụng của khách | Mô hình chấm điểm sức khoẻ |
| `/churn-prevention-playbook` | Chỉ báo cảnh báo sớm, chuỗi can thiệp, offer giữ chân | Mô hình thuê bao / định kỳ | Sổ tay phòng ngừa mất khách |
| `/nhac-mua-lai-theo-chu-ky` | Tính chu kỳ tiêu dùng thật, chọn cửa sổ nhắc, viết nội dung từng mốc | Dữ liệu mua lặp lại | Hệ nhắc mua lại + cách đo tỷ lệ quay lại |
| `/crm-lifecycle-builder` | Dữ liệu cần lưu, phân nhóm, trạng thái, nuôi dưỡng, tái mua, kích hoạt lại | Danh sách khách | Hệ CRM + luồng chăm sóc |
| `/complaint-resolution` | Kịch bản đồng cảm, đường leo thang, phương án bù đắp | — | Khung xử lý khiếu nại |
| `/voice-of-customer` | Cách thu thập, khung phân tích, phân phối insight tới các bộ phận | Có kênh tiếp xúc khách | Chương trình lắng nghe khách hàng |

> [!important] Chọn đúng skill giữ khách theo tham số `mo-hinh-mua-lai`
> | Giá trị tham số | Skill đúng | Skill sai |
> |---|---|---|
> | `lien-tuc` (thuê bao, khách ngừng lúc nào cũng được) | `/churn-prevention-playbook` — chấm điểm sức khoẻ, can thiệp liên tục | Chiến dịch dồn vào cửa sổ gia hạn |
> | `theo-ky` (có điểm tái quyết định cố định) | `/nhac-mua-lai-theo-chu-ky` — nhắc đúng cửa sổ | Theo dõi sức khoẻ liên tục |
>
> `/kiem-tra-cong 10` kiểm chính xác điều này. Chạy sai loại là làm việc vô ích.

---

### Nhóm 10 — Đào Tạo & Sản Phẩm Số (4 skill)

**Giá trị:** biến chuyên môn trong đầu thành sản phẩm bán được hoặc công cụ thu lead.

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/course-outline` | Mô-đun, bài học, mục tiêu học tập, bài tập, định dạng | Chương trình khoá học hoàn chỉnh |
| `/lesson-plan` | Mục tiêu, hoạt động, đánh giá, điều chỉnh theo trình độ | Giáo án một buổi cụ thể |
| `/workshop-builder` | Nghị trình, bài tập, tài liệu phát, cẩm nang điều phối | Chương trình workshop |
| `/webinar-planner` | Dàn ý, cấu trúc slide, chuỗi email quảng bá, trang đăng ký, theo đuôi | Kế hoạch webinar trọn gói |

**Phân biệt hai skill webinar dễ nhầm:**
- `/webinar-planner` (nhóm 10) — **tổ chức** buổi: quảng bá, đăng ký, slide, theo đuôi.
- `/webinar-sales-script` (nhóm 07) — **kịch bản chốt đơn** trong buổi.

Chạy webinar bán hàng thì cần cả hai: `/webinar-planner` dựng khung, `/webinar-sales-script` viết phần chào bán.

---

### Nhóm 11 — Vận Hành & Công Nghệ (9 skill)

**Giá trị:** trả lời câu hỏi "nếu người giỏi nhất nghỉ một tuần, chất lượng có tụt không?". Đây là nhóm biến doanh nghiệp phụ thuộc cá nhân thành doanh nghiệp có hệ thống.

**Khi nào dùng:** Bước 09 và Bước 12.

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/sop-builder` | Phỏng vấn cách bạn đang làm một việc → xuất thành quy trình chuẩn | File `QT — *.md` người khác làm theo được |
| `/quality-assurance-checklist` | Tiêu chí đạt / không đạt, quy trình duyệt | Checklist kiểm soát chất lượng |
| `/delegation-framework` | Ma trận trách nhiệm, mẫu bàn giao, theo dõi cam kết, leo thang | Hệ thống giao việc |
| `/retrospective` | Điều phối buổi rút kinh nghiệm (Bắt đầu/Dừng/Tiếp tục, 4L, Thuyền buồm) | Cải tiến làm được ngay |
| `/kiem-tra-cong` | Quét vault, chấm cổng Xong của một bước bằng bằng chứng thật | Danh sách còn thiếu gì, ở file nào, chạy skill nào để bịt |
| `/process-automation-audit` | Cơ hội tự động hoá + công cụ + ước tính lợi ích + thứ tự ưu tiên | Danh sách đã ưu tiên |
| `/ai-use-case-finder` | Nên bắt đầu áp dụng AI ở khâu nào cho đáng tiền nhất | Cơ hội AI + đánh giá khả thi |
| `/ke-hoach-hang-hoa` | Dự báo bán theo chiến dịch, ngưỡng đặt lại, thời gian chờ, tồn an toàn | Kế hoạch hàng — **chỉ cho sản phẩm vật lý** |
| `/viet-hoa-skill` | Dịch toàn văn file SKILL.md từ tiếng Anh sang tiếng Việt | Skill đọc được cho đội không đọc tiếng Anh |

**`/sop-builder` là skill có đòn bẩy cao nhất trong nhóm.** Cổng Bước 09 yêu cầu **≥3 quy trình** nếu `loai-san-pham: dich-vu`. Cổng Bước 12 kiểm số quy trình mới sinh ra so với tháng trước — nếu không tăng, doanh nghiệp đang đứng yên.

**`/ke-hoach-hang-hoa` chỉ dùng khi bán hàng vật lý.** Nếu `loai-san-pham: vat-ly`, cổng Bước 07 bắt buộc phải có file tồn kho cập nhật trong 7 ngày mới cho bật quảng cáo. Cháy hàng giữa lúc quảng cáo đang chạy là cách đốt tiền nhanh nhất.

---

### Nhóm 12 — Nhân Sự (1 skill)

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/training-manual` | Hướng dẫn từng bước, hình minh hoạ, câu hỏi kiểm tra, phần tra cứu | Cẩm nang cho người mới tự học |

**Phân biệt với `/sop-builder`:** quy trình chuẩn là *"làm việc này theo các bước sau"*. Cẩm nang đào tạo là *"đây là cách học để làm được việc này"*. Người mới cần cẩm nang; người đã biết việc cần quy trình.

---

### Nhóm 13 — Tài Chính & Giá (2 skill)

**Giá trị:** nhóm nhỏ nhưng chặn cửa cả Bước 04 và Bước 07. Không có hai con số này thì mọi quyết định marketing đều là đánh bạc.

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/breakeven-analysis` | Tách chi phí cố định / biến đổi, tính biên, mô phỏng kịch bản | **Bán bao nhiêu thì không lỗ** |
| `/unit-economics` | Biên đóng góp, thời gian hoàn vốn, tỷ lệ giá trị vòng đời trên chi phí thu hút | **Mô hình có lãi bền vững không** |

**Chạy hai skill này trước khi chạy bất kỳ skill nào ở nhóm 05.** `/ad-spend-calculator` cần chi phí tối đa mỗi khách — con số đó đến từ `/unit-economics`.

**Lỗi kinh điển:** "doanh thu ổn nhưng không có lãi". Gần như luôn là do chưa tính biên **từng dòng sản phẩm**. Tổng thể có lãi nhưng một dòng đang lỗ và đang được đẩy mạnh nhất.

---

### Nhóm 14 — Pháp Lý & Tuân Thủ (1 skill)

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/tuan-thu-nganh-vn` | Rà rủi ro quảng cáo và bán hàng tại Việt Nam theo ngành: mỹ phẩm, thực phẩm chức năng, giáo dục, bất động sản, y tế, tài chính | Câu chữ có rủi ro + giấy tờ cần có + cách diễn đạt thay thế an toàn |

**Chạy trước mỗi chiến dịch nếu bạn ở ngành có quản lý.** Cổng Bước 07 bắt buộc có file rà tuân thủ nếu ngành rủi ro cao.

Chi phí một lần chạy skill này: 15 phút. Chi phí bị phạt hoặc bị khoá tài khoản quảng cáo: lớn hơn nhiều.

---

### Nhóm 15 — Dữ Liệu & Đo Lường (12 skill)

**Giá trị:** trả lời được câu *"tháng trước tăng hay giảm, và **vì sao**"*. Biết tăng giảm mà không biết vì sao thì không phải đo lường — đó là đọc số.

**Khi nào dùng:** Bước 11. Nhưng `/do-luong-tracking` phải chạy **trước** khi bật quảng cáo, không phải sau.

#### Cụm A — Dựng hệ đo trước khi có số

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/marketing-measurement-designer` | Cây mục tiêu, KPI, công thức, đơn vị, nguồn dữ liệu, ngưỡng cảnh báo | Hệ đo lường chuẩn hoá |
| `/do-luong-tracking` | Google Analytics 4, Google Tag Manager, quy ước đặt tên sự kiện, UTM | Kế hoạch tracking + mẫu sự kiện cho kênh chốt khách Việt Nam (bấm gọi, Zalo, Messenger) + lưu ý Nghị định 13/2023 |
| `/kpi-dashboard` | Chỉ số, mục tiêu, chỉ báo trạng thái, theo dõi xu hướng | Dashboard toàn cảnh sức khoẻ |
| `/attribution-model` | Ánh xạ kênh, logic phân bổ trọng số | **Kênh nào thật sự tạo ra đơn hàng** |

#### Cụm B — Phân tích khi đã có số

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/marketing-performance-analysis` | Phân tích theo mục tiêu, phễu, thời gian, phân khúc | Biến động + driver + cơ hội hành động |
| `/conversion-funnel-analysis` | Chỗ rơi rớt, thứ tự ưu tiên tối ưu, mức so chuẩn | **Khách mất ở khúc nào** |
| `/marketing-root-cause` | Tách triệu chứng khỏi nguyên nhân, lần theo chuỗi nhân quả tới điểm gãy | Nguyên nhân gốc |
| `/cohort-analysis` | Nhóm khách theo kỳ: giữ chân, doanh thu, hành vi theo thời gian | **Khách vào tháng nào ở lại lâu hơn và vì sao** |
| `/thu-nghiem-ab` | Giả thuyết, cỡ mẫu, ý nghĩa thống kê + **cảnh báo ngưỡng traffic tối thiểu** | Thiết kế thử nghiệm + phương án thay thế cho site nhỏ |
| `/nps-survey` | Đo mức độ sẵn sàng giới thiệu + câu hỏi đào sâu + hành động theo nhóm | Khảo sát + kế hoạch hành động |

#### Cụm C — Biến số thành quyết định

| Skill | Giải quyết chuyện gì | Nhận được gì |
|---|---|---|
| `/marketing-report-writer` | Báo cáo **trả lời trước**, có số, nguyên nhân, hành động, trách nhiệm | Báo cáo dùng được trong họp |
| `/chuan-bi-hop-tuan` | Đọc số kỳ vừa rồi trong vault → sinh nghị trình cụ thể | Ba câu đáng bàn nhất + số liệu + việc treo + đề xuất quyết định |

**`/chuan-bi-hop-tuan` là skill tiết kiệm thời gian nhất trong nhóm.** Thay vì nghị trình cố định chung chung, nó đọc số thật trong vault rồi nói: *tuần này chỉ có ba chuyện đáng bàn, đây là số liệu kèm theo.*

**Combo chuẩn — khi thấy số xấu:**
```
/marketing-root-cause  →  tìm ra điểm gãy thật
     ↓
/conversion-funnel-analysis (nếu gãy ở phễu)
hoặc /ads-performance-diagnostic (nếu gãy ở quảng cáo)
hoặc /cohort-analysis (nếu gãy ở giữ chân)
     ↓
/thu-nghiem-ab  →  kiểm chứng bằng số thay vì tranh cãi
     ↓
/marketing-report-writer  →  ghi lại để lần sau không lặp lại
```

**Lỗi hay gặp:** cài tracking sau khi đã chạy quảng cáo được một tháng. Một tháng dữ liệu đó mất trắng, không dựng lại được. `/do-luong-tracking` phải chạy ở Bước 05–06, không phải Bước 11.

**Lưu ý về `/thu-nghiem-ab`:** skill có cảnh báo ngưỡng traffic tối thiểu. Website nhỏ chạy A/B test là tự lừa mình — kết quả nhiễu hơn tín hiệu. Skill sẽ đề xuất phương án thay thế cho site nhỏ.

---

## Phần 4 — Nhóm sinh mã nguồn: Pipeline làm landing page (14 skill)

**Đây là ngoại lệ lớn nhất của vault.** 14 skill này **không viết note** — chúng dựng một website Next.js chạy được, có thanh toán VietQR, có email tự động, có chatbot, có dashboard quản trị.

**Vault vẫn là nơi ra quyết định. `output/` là nơi mã chạy.**

### 4a. Thứ tự chạy — thứ tự có ý nghĩa, đừng nhảy bước

Mỗi skill đọc đầu ra của skill trước (`offer.json`, `lib/leads-supabase.ts`…). Chạy sai thứ tự là không có chỗ để gắn.

```
/market-research
   ↓  01-niche-research.html + .json
/biz-offer-alex-hormozi
   ↓  offer.json + conversion-copy.md
/ui-ux-pro-max                  ← dựng Next.js vào output/<slug>/landing-page/
   ↓
/biz-setup-sepay-payment        ← thanh toán VietQR + lib/leads-supabase.ts
   ↓
/biz-email-setup                ← email tự động qua SMTP
   ↓
/biz-telegram-payment-notify    ← báo Telegram khi có đơn
   ↓
/biz-nextjs-chatbot-openrouter  ← chatbot tư vấn góc màn hình
   ↓
/biz-deploy-vercel              ← lên sóng
   ↓
/biz-admin-leads-dashboard      ← trang /admin xem lead, gửi email hàng loạt
```

| Skill | Làm gì | Học viên nhận được gì |
|---|---|---|
| `/market-research` | Đo cầu, khả năng chi trả, giá đối thủ, unit economics cho ngách | Điểm ngách 100 + quyết định làm/không làm |
| `/biz-offer-alex-hormozi` | Đóng gói offer theo $100M Offers: Value Equation, bonus stack, bảo hành, khan hiếm | `offer.json` + báo cáo + copy chốt đơn |
| `/ui-ux-pro-max` | Dựng trang Next.js production: 67 style, 96 bảng màu, 57 cặp font | Website chạy được, thiết kế nhất quán |
| `/biz-setup-sepay-payment` | Thanh toán VietQR: tài khoản Sepay, liên kết ngân hàng, Supabase 4 bảng, webhook | Luồng thanh toán chạy thật |
| `/biz-email-setup` | Email tự động sau khi khách điền form + email báo chủ | Auto-responder + email thông báo |
| `/biz-telegram-payment-notify` | Bot Telegram báo khi có đơn thanh toán | Thông báo tức thì trên điện thoại |
| `/biz-nextjs-chatbot-openrouter` | Chatbot AI tư vấn góc dưới phải, tự lưu lead từ hội thoại | Widget chat + knowledge base FAQ |
| `/biz-deploy-vercel` | Đưa trang lên sóng | URL live + hướng dẫn tên miền riêng |
| `/biz-admin-leads-dashboard` | Trang `/admin`: KPI, biểu đồ, danh sách khách, gửi email hàng loạt | Dashboard CRM |

**Ba skill nâng cấp — chạy sau khi pipeline lõi đã xong:**

| Skill | Làm gì | Điều kiện |
|---|---|---|
| `/biz-affiliate-system` | Link `?aff=CODE`, cookie 30 ngày, hoa hồng theo bậc, portal đối tác | Cần Sepay + Supabase đã chạy |
| `/biz-admin-google-auth` | Đổi `/admin` từ mật khẩu sang đăng nhập Google + danh sách cho phép | Cần `/biz-admin-leads-dashboard` |
| `/biz-i18n-landing-page` | Nút chuyển ngôn ngữ, đa ngôn ngữ không đổi URL | Cần trang đã build xong |

### 4b. Quy tắc bắt buộc khi sinh mã — học viên phải nhớ

- **Chữ khách đọc được: tiếng Việt, xưng "anh/chị".** Copy trang, email, thông báo lỗi, tin Telegram. Tên biến và tên hàm giữ tiếng Anh.
- **Giá lẻ kiểu VND:** `499.000đ`, `999.000đ` — không dùng USD, không số tròn.
- **Regex số điện thoại `^(0|\+84)[0-9]{9}$`** — dùng ở cả client lẫn server, **không được nới lỏng**.
- **Form đúng ba trường:** họ tên, số điện thoại, email. Thêm trường phải có lý do rõ ràng.
- **Skill đề xuất, người dùng chọn.** Skill không được tự chốt bonus, bảo hành hay giá.

### 4c. Chạy mã

```bash
cd output/<slug>/landing-page
npm install
npm run dev      # http://localhost:3000
npm run build    # cổng kiểm tra duy nhất — không có test, không có lint
```

> [!danger] Không bao giờ chạy `npm install` ở gốc vault
> Không có `package.json` ở đó, và `node_modules` rơi vào gốc vault sẽ làm Obsidian đơ.

### 4d. Sau khi chạy — ghi ngược vào vault

Đây là chỗ dễ hỏng nhất: chạy pipeline xong rồi **quên ghi tri thức ngược vào vault**, để mọi thứ nằm chết trong `output/`.

| Kết quả | Ghi vào |
|---|---|
| Kết luận nghiên cứu ngách, quyết định làm/không làm | `04. Resources/Market & Competitor Research/` |
| Offer đã chốt: giá, bonus, bảo hành | `00. Business Context/Sản Phẩm & Dịch Vụ/[Tên gói].md` |
| **Quyết định giá bán** | `Decisions/` — **hỏi chủ doanh nghiệp xác nhận trước** |
| URL trang đã lên sóng, ngày lên, phiên bản | `03. Areas/Marketing Channels/` |
| Lead thu được, tỷ lệ chuyển đổi | `03. Areas/Sales Pipeline & CRM/` + `03. Areas/Analytics & Reporting/` |

> Trang đã lên sóng mà không có note nào trong vault trỏ tới nó là một **note mồ côi ngược** — vi phạm nguyên tắc "không note mồ côi".

---

## Phần 5 — Các cặp skill dễ nhầm

Sau khi nhập nhóm skill landing page, có vài cặp trùng vai. **Chọn theo bảng này, đừng chạy cả hai.**

| Việc cần làm | Dùng | Không dùng |
|---|---|---|
| Nghiên cứu ngách để **quyết định có làm sản phẩm không** | `/nghien-cuu-thi-truong` — có điểm ngách 100 và khuyến nghị làm/không làm | `/market-research` |
| Nghiên cứu ngách để **lấy đầu vào cho pipeline landing page** | `/market-research` — sinh file mà các skill sau đọc được | `/nghien-cuu-thi-truong` |
| Đóng gói offer để **bán trên landing page** | `/biz-offer-alex-hormozi` — sinh `offer.json` bắt buộc cho `/ui-ux-pro-max` | `/thiet-ke-offer` |
| Đóng gói offer để **báo giá, bán qua tư vấn** | `/thiet-ke-offer` | `/biz-offer-alex-hormozi` |
| Dựng trang bán hàng **chạy được, có thanh toán** | `/ui-ux-pro-max` | `/landing-page-copy`, `/sales-page` |
| Viết copy cho trang **người khác sẽ dựng** (Ladipage, Wix) | `/landing-page-copy` hoặc `/sales-page` | `/ui-ux-pro-max` |

**Cách nhớ nhanh:** skill có tiền tố `biz-` và `/ui-ux-pro-max`, `/market-research` là nhóm **sinh mã nguồn**. Còn lại là nhóm **sinh note**.

### Hai skill đã ngừng dùng

| Skill | Trạng thái | Thay bằng |
|---|---|---|
| `/biz-sales-page-layout` | Deprecated 2026-05-14 | `/ui-ux-pro-max` |
| `/biz-sales-page-copy` | Deprecated 2026-05-14 | `/ui-ux-pro-max` |

**Không gọi hai skill này bằng từ khoá cũ** như "tạo sales page", "viết copy sales page". Chỉ dùng khi bạn gọi đích danh tên skill và biết rõ vì sao.

---

## Phần 6 — Lộ trình học đề xuất

### Buổi 1 — Nạp bộ não (2–3 giờ)

| Việc | Skill | Kết quả kiểm được |
|---|---|---|
| Phỏng vấn mô hình kinh doanh 9 ô | `/mo-hinh-kinh-doanh` | `00. Business Context/` có Business Model Canvas + 6 tham số |
| Bịt các khoảng trống còn lại | `/hoan-tat-business-context` | Chân Dung Doanh Nghiệp > 500 từ, Brand Voice đủ mục |
| Chấm cổng | `/kiem-tra-cong 02` | Không còn dấu ❌ |
| Tập ghi việc hằng ngày | `/ghi-cuoc-gap` | Một biên bản thật trong `Meetings/` |

**Bài tập về nhà:** ghi lại 3 cuộc trao đổi khách gần nhất bằng `/ghi-cuoc-gap`. Mục tiêu không phải là dữ liệu — là tạo thói quen.

### Buổi 2 — Biết mình đứng ở đâu (2 giờ)

| Việc | Skill |
|---|---|
| Chẩn đoán 12 bước (nếu đã chạy ≥ 2 năm) | `/chan-doan-nhanh` |
| Phân tích 3 đối thủ gần nhất | `/phan-tich-doi-thu` |
| Tính điểm hoà vốn và biên từng dòng | `/breakeven-analysis` → `/unit-economics` |

**Bài tập:** trả lời được bằng con số — *bán bao nhiêu đơn một tháng thì hoà vốn?* Không trả lời được là chưa qua buổi này.

### Buổi 3 — Đóng gói cái mình bán (2–3 giờ)

```
/thiet-ke-offer  →  /offer-message-audit  →  /pricing-strategy  →  /service-guarantee
```

**Bài tập:** một hồ sơ sản phẩm hoàn chỉnh trong `00. Business Context/Sản Phẩm & Dịch Vụ/`, **có giá cụ thể**. Cổng Bước 04 yêu cầu mọi hồ sơ sản phẩm đều phải có giá.

### Buổi 4 — Dựng đường đi tới đơn hàng (3 giờ)

```
/customer-journey-map  →  /sales-funnel-builder  →  /lead-magnet
     ↓
/do-luong-tracking     ← cài tracking TRƯỚC khi có traffic
```

### Buổi 5 — Nội dung chạy đều (3 giờ)

```
/content-pillar-builder  →  /content-ideation  →  /content-plan-builder
     ↓
/social-media-calendar
```

**Bài tập:** viết và đăng 5 bài thật. Cổng Bước 06 yêu cầu **≥5 file** trong `Content Đã Đăng/`.

### Buổi 6 — Bán hàng có kịch bản (2–3 giờ)

```
/sales-script  →  /objection-handler  →  /chot-don-qua-zalo (hoặc /chot-don-qua-inbox)
```

**Bài tập:** sổ tay xử lý từ chối có **≥10 câu từ chối** kèm câu trả lời. Đây là yêu cầu của cổng Bước 08.

### Buổi 7 — Quảng cáo có van an toàn (2 giờ)

```
/tuan-thu-nganh-vn (nếu ngành có quản lý)
     ↓
/ad-spend-calculator  →  /ads-strategy-planner  →  /ads-copywriting
```

**Bài tập:** viết ra hai con số trước khi bật quảng cáo — **ngưỡng dừng** và **chi phí tối đa mỗi khách**.

### Buổi 8 — Đọc số và cải tiến (2 giờ)

```
/kpi-dashboard  →  /marketing-report-writer  →  /chuan-bi-hop-tuan
     ↓
/retrospective  →  /sop-builder
```

**Bài tập cuối khoá:** chạy `/kiem-tra-cong tất cả`. Đếm xem còn bao nhiêu dấu ❌.

---

## Phần 7 — Mười lỗi học viên hay mắc

**1. Gọi skill viết lách khi `00. Business Context/` còn trống.**
Kết quả nhạt không phải lỗi AI. Chạy `/mo-hinh-kinh-doanh` trước.

**2. Tự đặt ngưỡng thời gian.**
"Nhắc lại sau 3 ngày" là con số ở đâu ra? Hệ thống tính từ `chu-ky-ban-ngay`. Sửa lẻ một ngưỡng làm hỏng tính nhất quán của toàn bộ.

**3. Đọc kết quả trong chat rồi đóng phiên.**
Không ghi vào vault thì coi như chưa làm. Luôn kiểm đường dẫn file skill báo lại.

**4. Chạy quảng cáo trước khi biết hoà vốn.**
Bước 07 xây trên nền Bước 04. Không có CPA trần thì bạn không biết mình đang lãi hay lỗ.

**5. Cài tracking sau khi đã chạy quảng cáo.**
Dữ liệu tháng đầu mất trắng, không dựng lại được.

**6. Sửa creative khi quảng cáo không ra đơn.**
Gốc thường ở offer hoặc phễu. Chạy `/ads-performance-diagnostic` trước.

**7. Bỏ qua `/content-repurpose`.**
Một bài blog tốt nên đẻ ra 5 bài đăng, 1 email, 1 kịch bản video. Bỏ bước này là bỏ 80% giá trị đã bỏ công làm.

**8. Chạy cả hai skill trong một cặp trùng vai.**
Ví dụ chạy cả `/thiet-ke-offer` và `/biz-offer-alex-hormozi`. Xem bảng Phần 5.

**9. Không dùng `/ghi-cuoc-gap`, gõ tay bốn chỗ.**
Ma sát ghi chép là nguyên nhân số một khiến hệ thống chết. Luôn chọn đường ít gõ nhất.

**10. Tự tick checklist thay vì chạy `/kiem-tra-cong`.**
Checklist người tự tick là checklist luôn đầy đủ. Chỉ bằng chứng trong vault mới nói thật.

---

## Phần 8 — Câu hỏi thường gặp

**Hỏi: Tôi phải học thuộc 111 tên skill à?**
Không. Mô tả việc bằng tiếng Việt, Claude tự chọn. Chỉ cần nhớ khoảng 10 skill dùng hằng ngày: `/ghi-cuoc-gap`, `/chuan-bi-hop-tuan`, `/kiem-tra-cong`, `/caption-writer`, `/content-repurpose`, và vài skill thuộc bước bạn đang làm.

**Hỏi: Có phải chạy đủ 12 bước theo thứ tự không?**
Doanh nghiệp mới (dưới 1 năm): có, đi tuần tự. Doanh nghiệp đã chạy ≥ 2 năm: chạy `/chan-doan-nhanh`, nó sẽ chỉ 2–3 bước yếu nhất. **Tối đa 3 bước một đợt** — nhiều hơn là không ai làm nổi.

**Hỏi: AI có tự chốt giá cho tôi không?**
Không. Quyết định về giá, ngân sách và cam kết với khách luôn phải được chủ doanh nghiệp xác nhận trước khi ghi vào `Decisions/`. Skill đề xuất, người quyết.

**Hỏi: AI có bịa số không?**
Không được phép. Nguyên tắc bắt buộc: không có dữ liệu thì ghi rõ "chưa có dữ liệu" và hỏi lại. Khi phân tích, skill phải tách rõ đâu là **số liệu thật**, đâu là **suy luận**, đâu là **giả định chưa kiểm chứng**. Nếu bạn thấy một con số đẹp mà không rõ nguồn — hỏi lại ngay.

**Hỏi: Vì sao không có nhóm 09?**
Đánh số nhóm có khoảng trống. Không thiếu skill nào — 14 nhóm hiện có phủ đủ 97 skill tư vấn và vận hành.

**Hỏi: Hệ thống chạy chậm, chọn skill kém chính xác thì làm sao?**
111 skill là vượt ngưỡng khuyến nghị (dưới 60). Cách gỡ: tạo thư mục `30. Thư Viện Skill/_Kho Skill/`, chuyển các skill ít dùng sang đó, chỉ giữ trong `.claude/skills/` những skill của giai đoạn đang làm. Ví dụ khi tập trung làm landing page thì tắt bớt nhóm `ads-*`, `marketing-*`, `lesson-plan`, `course-outline`, `workshop-builder`.

**Hỏi: Skill viết bằng tiếng Anh thì đầu ra có phải tiếng Anh không?**
Không. Một số skill nhập từ thư viện nước ngoài còn phần hướng dẫn nội bộ bằng tiếng Anh — đó chỉ là hướng dẫn cho AI. **Đầu ra luôn phải tiếng Việt.** Ngoại lệ duy nhất là mã nguồn trong `output/` (tên biến, tên hàm giữ tiếng Anh) — nhưng chữ khách hàng đọc được vẫn phải tiếng Việt.

**Hỏi: Skill yêu cầu file không tồn tại thì sao?**
Vài skill nhập từ nước ngoài sẽ tìm file kiểu `.agents/product-marketing.md`. Vault này không dùng đường dẫn đó. Khi gặp, thay bằng `00. Business Context/Chân Dung Doanh Nghiệp.md` + `Business Model Canvas — [Tên].md`.

---

## 🔗 Kết nối với

- [[Vault SME — Hướng Dẫn]] — kiến trúc thư mục PARA + AI Brain
- [[CLAUDE]] — quy ước bắt buộc, bảng ghi kết quả đầy đủ
- [[Hồ Sơ Mô Hình Kinh Doanh]] — 6 tham số điều khiển toàn hệ thống
- [[_MOC 00. Business Context]] — mục lục nguồn sự thật
- [[_MOC Landing Page & Thanh Toán]] — ba sơ đồ thuật toán của pipeline sinh mã
