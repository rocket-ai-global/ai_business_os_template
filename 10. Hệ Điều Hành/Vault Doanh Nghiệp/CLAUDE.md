# CLAUDE.md — Quy ước bắt buộc khi làm việc trong vault này

Claude đọc file này **trước tiên**, trước cả khi chạy bất kỳ skill nào.

> Đây không phải codebase phần mềm — không có build/lint/test. Đây là vault Obsidian (Markdown + `.canvas`; định dạng `.base` được bật nhưng vault hiện chưa có file nào). "Chạy" nghĩa là gọi skill (`/tên-skill`) để đọc/ghi note.
>
> Ngoại lệ duy nhất có build là `output/` — xem mục 8d.

---

## 0. QUY TẮC NGÔN NGỮ — ƯU TIÊN CAO NHẤT

**Mọi thứ Claude nói ra và mọi file Claude tạo trong vault này đều bằng TIẾNG VIỆT.**

Cụ thể:

- Trả lời người dùng: tiếng Việt.
- Nội dung file tạo mới (`.md`, `.canvas`, `.base`): tiếng Việt.
- Tiêu đề, heading, tên cột bảng, nhãn biểu đồ: tiếng Việt.
- Tên file: tiếng Việt có dấu, theo quy ước ở mục 4.

**Quan trọng — file skill viết bằng tiếng Anh không có nghĩa là kết quả phải tiếng Anh.** Một số skill trong `.claude/skills/` còn phần hướng dẫn nội bộ bằng tiếng Anh. Đó chỉ là *hướng dẫn cho Claude*. **Đầu ra luôn phải là tiếng Việt.** Nếu một skill yêu cầu xuất ra tiếng Anh, bỏ qua yêu cầu đó và xuất tiếng Việt.

Ngoại lệ duy nhất được giữ nguyên tiếng Anh:

- Thuật ngữ đã thành chuẩn không có từ Việt tương đương gọn hơn: `SEO`, `ROAS`, `CPM`, `CTR`, `CTA`, `landing page`, `email`, `webinar`, `pipeline`.
- Mã skill (`/blog-post`), tên trường frontmatter (`tags`, `type`), tên file cấu hình.
- Đoạn mã, tên hàm, URL, mã màu.
- **Mọi thứ bên trong `output/`** — xem mục 8. Đây là mã nguồn thật, không phải note: tên biến, tên hàm, tên file `.tsx`/`.ts`, tên bảng và cột database, biến môi trường, thông điệp commit đều giữ tiếng Anh. **Nhưng chữ khách hàng đọc được thì vẫn phải tiếng Việt** — copy trên trang, nội dung email tự động, thông báo lỗi hiện cho người dùng, tin nhắn Telegram.

Viết cho **chủ doanh nghiệp Việt Nam**: câu ngắn, không dịch máy, không sính chữ. Nếu buộc dùng thuật ngữ tiếng Anh lần đầu, mở ngoặc giải thích một lần rồi thôi.

---

## 1. Vault này là gì

Vault Obsidian PARA + AI Brain cho **DUY NHẤT 1 doanh nghiệp**. Mọi nội dung (khách hàng, đối thủ, sản phẩm, chiến dịch) đều thuộc về một công ty duy nhất.

**Không** tạo thư mục công ty con. Một công ty được phép có nhiều dòng sản phẩm và nhiều phân khúc — mỗi thứ là một file riêng trong cùng `00. Business Context/`.

Kiến trúc đầy đủ: [[Vault SME — Hướng Dẫn]].

## 2. Nguồn sự thật — đọc TRƯỚC khi làm bất cứ việc gì

Toàn bộ ngữ cảnh doanh nghiệp nằm ở **`00. Business Context/`**. Đây là nguồn sự thật duy nhất.

| File | Nội dung | Đọc khi |
|---|---|---|
| `Hồ Sơ Mô Hình Kinh Doanh.md` | **6 tham số điều khiển toàn hệ thống** | **ĐỌC ĐẦU TIÊN, trước mọi khuyến nghị có ngưỡng thời gian, nhịp đo, hoặc thiết kế phễu** |
| `Chân Dung Doanh Nghiệp.md` | Định vị, khách hàng lý tưởng | Mọi việc marketing/bán hàng |
| `Brand Voice — Giọng Thương Hiệu.md` | Giọng nói, từ nên/tránh, câu mẫu | Viết content, ads, email |
| `Business Model Canvas — [Tên].md` | 9 khối mô hình kinh doanh | Tư vấn giá, đóng gói offer |
| `MHKD/Phân Khúc Khách Hàng/PK*.md` | Chi tiết từng nhóm khách | Xác định viết cho ai |
| `MHKD/Giá Trị Cốt Lõi/GT*.md` | Chi tiết từng giá trị bán | Làm thông điệp |
| `Sản Phẩm & Dịch Vụ/` | Hồ sơ từng gói: tính năng, **giá**, USP | Báo giá, viết bán hàng |
| `Định Vị Thương Hiệu.md` | Định vị so với đối thủ, lý do khách chọn | Làm thông điệp, so sánh cạnh tranh, viết trang bán hàng |
| `Đánh Giá Mô Hình Kinh Doanh — [Tên].md` | **Mâu thuẫn và rủi ro đã biết của mô hình** | Trước mọi tư vấn chiến lược — đọc để không đề xuất lại thứ đã bị bác |
| `AI-Sale-Assistant.md` | AI được và không được tự làm gì | Trước khi tự động hoá |
| `[Mẫu] Chân Dung CEO.md` | Thương hiệu cá nhân người sáng lập | Khi thương hiệu gắn với CEO — **hiện vẫn là bản mẫu chưa điền**, đừng đi tìm file `Chân Dung CEO — [Tên].md` |

**Nếu file nào còn là bản mẫu trống:** báo cho người dùng biết đang thiếu ngữ cảnh gì và gợi ý chạy `/mo-hinh-kinh-doanh` rồi `/hoan-tat-business-context`. **Tuyệt đối không bịa** thông tin về doanh nghiệp.

Doanh nghiệp của vault này là **Rocket Agent** — tên file thật đã thay `[Tên]`: `Business Model Canvas — Rocket Agent.md`, `Đánh Giá Mô Hình Kinh Doanh — Rocket Agent.md`, `MHKD/_MHKD Rocket Agent — Tổng Quan.md`. Có 3 phân khúc (`PK1`–`PK3`) và 4 giá trị cốt lõi (`GT1`–`GT4`).

Khi viết content cho thương hiệu cá nhân: đọc thêm `Nhật Ký CEO/` để lấy chuyện thật và quan điểm riêng. Chỉ dùng mục có `rieng_tu: no`; ưu tiên đoạn gắn `#hat-giong-content`, `#cau-chuyen`, `#quan-diem`.

## 2b. Không dùng ngưỡng cứng

Hệ thống **không có con số thời gian cố định nào**. Mọi ngưỡng tính từ `chu-ky-ban-ngay`:

| Việc | Công thức |
|---|---|
| Giữ lead tối đa | 1,5 × chu kỳ bán |
| Chạm lead nóng | 15 phút nếu chu kỳ < 30 ngày · 4 giờ nếu ≥ 30 ngày |
| Nhắc lại sau báo giá | 5% · 15% · 30% chu kỳ bán |
| Nhịp đọc số | < 30 ngày: tuần · 30–90: hai tuần · > 90: tháng |

**Luôn đọc trường `trang-thai` trong frontmatter trước khi dùng bất kỳ ngưỡng nào.** Có ba trạng thái, xử lý khác nhau:

| `trang-thai` | Nghĩa | Làm gì |
|---|---|---|
| `da-dien` | Chủ doanh nghiệp đã xác nhận, có dữ liệu thật | Dùng ngưỡng bình thường, không cần rào trước |
| `da-dien-tam` | **AI suy ra từ mô hình kinh doanh, chưa đo thật** | Vẫn dùng ngưỡng, nhưng **mỗi lần đưa ra phải nói rõ nó dựa trên giả định gì** |
| chưa điền / còn bản mẫu | Không có gì để tính | **Hỏi người dùng chu kỳ bán trước khi đưa ra bất kỳ ngưỡng nào.** Đừng mặc định 14 ngày |

**Hiện tại vault đang ở `da-dien-tam`** với `chu-ky-ban-ngay: 45` — con số lấy theo [[PK1 — SME Có Đội Bán Hàng & CSKH]], chưa đo trên khách thật. Bốn ngưỡng đã tính sẵn, dùng luôn khỏi tính lại:

| Việc | Ngưỡng hiện hành |
|---|---|
| Giữ lead tối đa trước khi trả về nhóm chung | **68 ngày** |
| Chạm lead nóng | **trong 4 giờ** (hạn cho *người* liên hệ lại; agent tự động vẫn phải trả lời ngay) |
| Nhắc lại sau khi gửi đề xuất | **ngày 2 · ngày 7 · ngày 14** |
| Nhịp đọc số | **hai tuần một lần** |

> **Không sửa lẻ từng ngưỡng.** Thấy một ngưỡng vô lý thì xem lại `chu-ky-ban-ngay` — sửa tham số gốc, cả hệ thống tự dịch theo. Sửa lẻ là cách làm hỏng tính nhất quán. Sau 5–10 khách đầu tiên, đo lại chu kỳ bán thật rồi đổi `trang-thai` thành `da-dien`.

## 2c. Mọi chữ khách đọc được đều phải qua Brand Voice

**Trước khi viết bất kỳ câu nào khách hàng sẽ đọc, đọc `00. Business Context/Brand Voice — Giọng Thương Hiệu.md` trước.** Quy tắc này áp cho toàn bộ skill, kể cả skill không tự nhắc tới nó.

Áp dụng khi viết: bài đăng, caption, blog, quảng cáo, email, tin nhắn Zalo và inbox, kịch bản gọi điện, kịch bản video, copy landing page, câu trả lời của chatbot, thông báo lỗi hiện cho người dùng, tin Telegram.

Đọc tối thiểu **mục 0 — Tra nhanh 30 giây** (xưng hô · 4 thuộc tính · từ nên dùng · từ cấm · độ dài câu). Viết dài hoặc viết cho một kênh cụ thể thì đọc thêm mục 4, 5, 6 và mục 8 để lấy câu mẫu.

| Tình huống | Làm gì |
|---|---|
| File Brand Voice đã có | Đọc trước, viết theo. **Không tự chế giọng khác.** |
| File chưa có | Báo người dùng đang thiếu giọng thương hiệu, đề nghị chạy `/brand-voice-guide`. Nếu họ muốn viết ngay, viết — nhưng nói rõ đây là giọng tạm và sẽ phải sửa lại sau. |
| Skill gốc có mẫu câu tiếng Anh | Bỏ mẫu đó. Giọng trong Brand Voice thắng mọi mẫu có sẵn trong skill. |
| Giọng trong file đá với yêu cầu người dùng lần này | Hỏi lại. Đừng tự chọn bên nào. |

> **Sửa giọng thì sửa ở một chỗ.** Thấy câu chữ không đúng chất thương hiệu thì sửa `Brand Voice — Giọng Thương Hiệu.md`, đừng sửa từng bài. Sửa từng bài là cách hệ thống mất tính nhất quán sau ba tháng.

## 3. Ghi kết quả vào đâu

Đọc ở `00. Business Context/`. **Ghi** vào đúng chỗ dưới đây — không đổ hết vào `01. Inbox/`.

| Loại kết quả | Ghi vào |
|---|---|
| Content đã viết/đăng | `03. Areas/Brand & Content/Content Đã Đăng/` |
| Số liệu, báo cáo đo lường | `03. Areas/Analytics & Reporting/` — chọn đúng nhánh: `Báo Cáo Ngày/` · `Báo Cáo Tuần/` · `Báo Cáo Quý/` · `Tương Tác Mạng Xã Hội/` · `Chăm Sóc Khách Hàng/` |
| Trạng thái deal, pipeline | `03. Areas/Sales Pipeline & CRM/` |
| Kênh marketing đang chạy | `03. Areas/Marketing Channels/` |
| Chăm sóc sau bán | `03. Areas/Customer Success & Retention/` |
| Khách, lead, đối tác (từng người) | `People/` — ghi rõ thuộc phân khúc nào |
| Công ty khách, đối thủ, nhà cung cấp | `Companies/` |
| Biên bản gặp khách | `Meetings/` — bắt buộc link tới `People/` + `Companies/` |
| Quyết định giá, kênh, ngân sách | `Decisions/` — cần chủ doanh nghiệp xác nhận trước |
| Chiến dịch CÓ deadline | `02. Projects/` |
| Nghiên cứu thị trường, ngách | `04. Resources/Market & Competitor Research/` |
| Hồ sơ từng đối thủ | `04. Resources/Market & Competitor Research/Đối Thủ/` — **1 file/đối thủ**, cập nhật nối thêm theo thời gian, không tạo file mới mỗi lần |
| Chứng thực, review, case study | `04. Resources/Feedback & Chứng Thực/` |
| Nhật ký cá nhân CEO | `Nhật Ký CEO/` |
| Nhật ký công việc hằng ngày | `Daily/` |
| Mục lục sống xuyên thư mục | `MOC/` — hiện có `MOC Tổng — Bản Đồ Vault.md`. Mục lục *của riêng một thư mục* thì đặt `_MOC [Tên].md` ngay trong thư mục đó |
| **Mã nguồn landing page, offer.html, báo cáo ngách** | `output/<slug>/` — **mã, không phải note.** Xem mục 8 |
| Tài liệu kỹ thuật landing page & thanh toán | `04. Resources/Landing Page & Thanh Toán/` |
| Việc đã đóng | `05. Archive/` — chuyển vào, **không xoá** |

## 3b. Ghi nhanh — dùng skill thay vì gõ tay bốn chỗ

Sau mỗi lần trao đổi với khách, **đừng bắt người dùng gõ bốn chỗ**. Gợi ý họ dùng `/ghi-cuoc-gap` — kể lại bằng lời tự nhiên, skill tự tạo biên bản, cập nhật hồ sơ khách, chuyển trạng thái pipeline và lưu câu khách nói vào thư viện.

Ma sát ghi chép là nguyên nhân số một khiến hệ thống chết. Luôn chọn đường ít gõ nhất cho người dùng.

## 4. Quy ước đặt tên file

- Content đã đăng: `YYYY-MM-DD — [Kênh] — [Tên bài].md`
- Biên bản họp: `YYYY-MM-DD — [Loại] — [Đối tượng].md`
- Quyết định: `YYYY-MM-DD — [Nội dung quyết định].md`
- Dự án: `[YYYY-MM] [Tên chiến dịch].md`
- Người: `[Họ Tên] — [Vai trò] (PK<số>).md`
- Mục lục của thư mục: `_MOC [Tên thư mục].md`
- Bản mẫu: đặt tiền tố `[Mẫu]` — copy ra rồi bỏ tiền tố khi dùng thật

## 5. Nguyên tắc bắt buộc

1. **Không note mồ côi.** Mọi note phải link ra ít nhất một note khác. Biên bản `Meetings/` phải link tới `People/` + `Companies/` + dự án liên quan.
2. **Không bịa số liệu.** Không có dữ liệu thì ghi rõ "chưa có dữ liệu" và hỏi người dùng. Không tự chế con số cho đẹp báo cáo.
3. **Tách fact / suy luận / giả định.** Khi phân tích, đánh dấu rõ đâu là số liệu thật, đâu là suy luận của Claude, đâu là giả định chưa kiểm chứng.
4. **Không xoá.** Việc đã xong thì chuyển sang `05. Archive/`.
5. **Quyết định về giá, ngân sách, cam kết với khách** — luôn hỏi xác nhận chủ doanh nghiệp trước khi ghi vào `Decisions/`.
6. **Tiền tệ mặc định là VND.** Nếu skill gốc dùng USD, quy đổi hoặc ghi rõ đơn vị. Định dạng số theo kiểu Việt Nam (1.000.000 đ).

## 6. Skill

**Đang bật 111 skill** trong `.claude/skills/`, chia hai nhóm:

- **97 skill tư vấn & vận hành** — sinh ra note trong vault (chiến lược, content, bán hàng, đo lường).
- **14 skill làm landing page** — sinh ra **mã nguồn** trong `output/`. Xem mục 8.

Gọi bằng `/tên-skill`, hoặc chỉ cần mô tả việc muốn làm bằng tiếng Việt — Claude tự nhận skill phù hợp.

Không chắc dùng skill nào? Gọi `/fullstack-marketing-operator` — skill này điều phối và chỉ đường sang skill đúng.

> [!warning] 111 skill là vượt ngưỡng khuyến nghị
> Mỗi skill bật lên đều chiếm bộ nhớ ngữ cảnh của Claude. Ngưỡng lành mạnh là **dưới 60**. Ở mức 111, Claude vẫn chạy nhưng chọn skill kém chính xác hơn và tốn ngữ cảnh hơn.
>
> **Cách gỡ khi thấy chậm:** tạo thư mục `30. Thư Viện Skill/_Kho Skill/`, chuyển các skill ít dùng sang đó, chỉ giữ lại trong `.claude/skills/` những skill của giai đoạn đang làm. Ví dụ khi tập trung làm landing page thì tắt bớt nhóm `ads-*`, `marketing-*`, `lesson-plan`, `course-outline`, `workshop-builder`.
>
> Lưu ý: thư mục `30. Thư Viện Skill/` **hiện chưa tồn tại** trong vault này, nên câu "còn 218 skill khác trong thư viện" ở các bản CLAUDE.md cũ là không đúng với thực tế hiện tại.

### 6b. Chọn skill khi có hai skill chồng chức năng

Sau khi nhập nhóm skill landing page, có vài cặp trùng vai. Chọn theo bảng này, đừng chạy cả hai:

| Việc cần làm | Dùng | Không dùng |
|---|---|---|
| Nghiên cứu ngách để **quyết định có làm sản phẩm không** | `/nghien-cuu-thi-truong` (bản Việt, có điểm ngách 100 và khuyến nghị làm/không làm) | `/market-research` |
| Nghiên cứu ngách để **lấy đầu vào cho pipeline landing page** | `/market-research` (sinh `output/<slug>/01-niche-research.html` mà các skill sau đọc được) | `/nghien-cuu-thi-truong` |
| **Đóng gói offer — mọi trường hợp** | `/biz-offer-alex-hormozi` (mặc định, xem ghi chú dưới bảng) | `/thiet-ke-offer` |
| Dựng trang bán hàng **chạy được, có thanh toán** | `/ui-ux-pro-max` | `/landing-page-copy`, `/sales-page` |
| Viết copy cho trang **người khác sẽ dựng** (hoặc trang trên Ladipage/Wix) | `/landing-page-copy` hoặc `/sales-page` | `/ui-ux-pro-max` |

> **Tạo offer thì mặc định dùng `/biz-offer-alex-hormozi`** — kể cả khi offer để báo giá hay bán qua tư vấn chứ không gắn với landing page. Đây là skill được đầu tư kỹ nhất trong hai skill: 9 phase có cổng xác nhận, rubric chấm Value Equation, ngân hàng bonus theo 5 ngách, 4 mẫu cam kết bảo đảm có sẵn câu chữ tiếng Việt. `/thiet-ke-offer` chỉ dùng khi người dùng gọi đích danh, hoặc khi chỉ cần chẩn đoán nhanh một offer đang có mà không cần đóng gói lại từ đầu.
>
> **Bù lại điểm yếu của nó:** `/biz-offer-alex-hormozi` không tự đọc và không tự ghi vault. Khi chạy, phải tự làm hai việc mà bản thân skill quên: (1) đọc trước `MHKD/Giá Trị Cốt Lõi/GT*.md` + `Sản Phẩm & Dịch Vụ/` (lấy giá đang bán, đừng bịa) + `Brand Voice — Giọng Thương Hiệu.md`; (2) chạy xong thì ghi offer đã chốt vào `00. Business Context/Sản Phẩm & Dịch Vụ/[Tên gói].md` và ghi quyết định giá vào `Decisions/` sau khi chủ doanh nghiệp xác nhận. Xem mục 8b.

**Hai skill đã ngừng dùng:** `/biz-sales-page-layout` và `/biz-sales-page-copy` (deprecated 2026-05-14). **Không kích hoạt chúng bằng từ khoá cũ** như "tạo sales page", "tạo landing page bán hàng", "viết copy sales page" — route sang `/ui-ux-pro-max`. Chỉ dùng khi người dùng gọi đích danh tên skill, hoặc khi cần một bản wireframe markdown để duyệt trước khi viết code.

> Hai skill này vẫn nằm trong `.claude/skills/` nên vẫn ăn ngữ cảnh dù không dùng. Nếu muốn kéo con số 111 xuống, đây là hai ứng viên chuyển đi đầu tiên.

### 6c. Có HAI cây skill — sửa một cây phải đồng bộ cây kia

| Thư mục | Số skill | Ai đọc |
|---|---|---|
| `.claude/skills/` | **111** = 97 tư vấn + 14 landing page | Claude Code |
| `.codex/skills/` | **97** — đúng nhóm tư vấn, **không có** 14 skill landing page | OpenAI Codex |

`.codex/skills/` là bản sao nhóm tư vấn cho một agent khác. **Sửa nội dung một skill trong `.claude/skills/` mà quên chép sang `.codex/skills/` sẽ khiến hai agent hành xử khác nhau trên cùng vault** — và không có gì cảnh báo. Khi sửa một skill thuộc nhóm 97:

1. Sửa ở `.claude/skills/<tên>/`.
2. Kiểm tra `.codex/skills/<tên>/` có tồn tại không — nếu có, chép sang.
3. Báo người dùng đã đồng bộ hai chỗ.

Nhóm 14 skill landing page **chỉ có ở `.claude/`** — không cần chép sang `.codex/`.

## 7. Nếu skill yêu cầu file không tồn tại

Vài skill nhập từ thư viện nước ngoài sẽ tìm file kiểu `.agents/product-marketing.md`. Vault này **không dùng đường dẫn đó**. Khi gặp, đọc thay bằng `00. Business Context/Chân Dung Doanh Nghiệp.md` + `Business Model Canvas — [Tên].md` và coi là tương đương. Đừng hỏi lại người dùng thông tin đã có sẵn trong đó.

---

## 8. Pipeline làm landing page — nhóm skill sinh ra MÃ NGUỒN

Đây là ngoại lệ lớn nhất của vault. 14 skill dưới đây **không viết note** — chúng dựng một website Next.js chạy được, có thanh toán, có email, có dashboard. Vault vẫn là nơi ra quyết định; `output/` là nơi mã chạy.

### 8a. Thứ tự chạy — thứ tự có ý nghĩa, đừng nhảy bước

```
/market-research
   ↓  01-niche-research.html + .json
/biz-offer-alex-hormozi
   ↓  offer.json + conversion-copy.md + 02-offer.html
/ui-ux-pro-max                    ← dựng Next.js vào output/<slug>/landing-page/
   ↓
/biz-setup-sepay-payment          ← thanh toán VietQR + lib/leads-supabase.ts
   ↓
/biz-email-setup                  ← email tự động qua SMTP
   ↓
/biz-telegram-payment-notify      ← báo Telegram khi có đơn
   ↓
/biz-nextjs-chatbot-openrouter    ← chatbot tư vấn góc màn hình
   ↓
/biz-deploy-vercel                ← lên sóng
   ↓
/biz-admin-leads-dashboard        ← trang /admin xem lead, gửi email hàng loạt
```

**Mỗi skill đọc đầu ra của skill trước** (`offer.json`, `lib/leads-supabase.ts`…). Chạy `/biz-email-setup` trước `/biz-setup-sepay-payment` sẽ không có chỗ để gắn.

**Ba skill nâng cấp, chạy sau khi pipeline lõi đã xong:**

| Skill | Làm gì | Điều kiện |
|---|---|---|
| `/biz-affiliate-system` | Hệ thống tiếp thị liên kết: link `?aff=CODE`, cookie 30 ngày, hoa hồng theo bậc, portal cho đối tác | Cần Sepay + Supabase đã chạy |
| `/biz-admin-google-auth` | Đổi `/admin` từ popup mật khẩu sang đăng nhập Google + danh sách cho phép | Cần `/biz-admin-leads-dashboard` đã chạy |
| `/biz-i18n-landing-page` | Thêm nút chuyển ngôn ngữ, đa ngôn ngữ không đổi URL | Cần trang đã build xong |

### 8b. Nối pipeline này với phần còn lại của vault

Đây là chỗ dễ hỏng nhất: chạy pipeline xong rồi **quên ghi tri thức ngược vào vault**, để mọi thứ nằm chết trong `output/`.

**Trước khi chạy — đọc từ vault:**

| Skill | Phải đọc trước |
|---|---|
| `/market-research` | `00. Business Context/Hồ Sơ Mô Hình Kinh Doanh.md` + `MHKD/Phân Khúc Khách Hàng/PK*.md` |
| `/biz-offer-alex-hormozi` | `MHKD/Giá Trị Cốt Lõi/GT*.md` + `Sản Phẩm & Dịch Vụ/` (giá hiện tại) + `Business Model Canvas — [Tên].md` |
| `/ui-ux-pro-max` | `Brand Voice — Giọng Thương Hiệu.md` — **màu, font, giọng chữ phải khớp thương hiệu**, không lấy mặc định của skill |
| `/biz-email-setup`, `/biz-nextjs-chatbot-openrouter` | `Brand Voice` + `AI-Sale-Assistant.md` (AI được tự trả lời gì, không được hứa gì) |

**Sau khi chạy — ghi ngược vào vault:**

| Kết quả | Ghi vào |
|---|---|
| Kết luận nghiên cứu ngách, điểm ngách, quyết định làm/không làm | `04. Resources/Market & Competitor Research/` |
| Offer đã chốt: giá, bonus, bảo hành, khan hiếm | `00. Business Context/Sản Phẩm & Dịch Vụ/[Tên gói].md` |
| **Quyết định giá bán** | `Decisions/` — **hỏi chủ doanh nghiệp xác nhận trước**, theo nguyên tắc 5 mục 5 |
| URL trang đã lên sóng, ngày lên, phiên bản | `03. Areas/Marketing Channels/` |
| Lead thu được, tỷ lệ chuyển đổi | `03. Areas/Sales Pipeline & CRM/` + `03. Areas/Analytics & Reporting/` |
| Chiến dịch có deadline gắn với trang này | `02. Projects/[YYYY-MM] [Tên chiến dịch].md` |

> Trang đã lên sóng mà không có note nào trong vault trỏ tới nó là một note mồ côi ngược — vi phạm nguyên tắc 1 mục 5.

### 8c. Quy ước bắt buộc khi sinh mã

- **Chữ khách đọc được: tiếng Việt, xưng "anh/chị".** Copy trang, email, thông báo lỗi, tin Telegram. Tên biến và tên hàm giữ tiếng Anh.
- **Giá lẻ theo kiểu VND:** `499.000đ`, `999.000đ` — không dùng USD, không dùng số tròn.
- **Regex số điện thoại là `^(0|\+84)[0-9]{9}$`** — dùng ở cả client lẫn server. **Không được nới lỏng.**
- **Form đúng ba trường:** họ tên, SĐT, email. Thêm trường phải có lý do rõ ràng.
- **Skill đề xuất, người dùng chọn.** Mỗi giai đoạn kết thúc bằng việc người dùng xác nhận. Skill không được tự chốt bonus, bảo hành hay giá.
- **Không emoji trong mã và trong commit** trừ khi người dùng yêu cầu. Emoji trong đối thoại thì được.
- Khi sửa một skill, trường `description` trong frontmatter là thứ quyết định khi nào skill kích hoạt — **giữ nguyên danh sách từ khoá USE-WHEN**.

### 8d. Chạy mã

```bash
cd output/<slug>/landing-page
npm install
npm run dev      # http://localhost:3000
npm run build    # cổng kiểm tra duy nhất — không có test, không có lint
```

**Không bao giờ chạy `npm install` ở gốc vault** — không có `package.json` ở đó, và `node_modules` rơi vào gốc vault sẽ làm Obsidian đơ.

`output/` đã được chặn khỏi Obsidian (`.obsidian/app.json` → `userIgnoreFilters`) và khỏi git (`.gitignore`). **Đừng gỡ hai dòng đó.**

### 8e. Dịch vụ bên ngoài

| Dịch vụ | Vai trò | Lưu ý |
|---|---|---|
| **Supabase** | Lưu lead và đơn hàng (4 bảng: `leads`, `phone_index`, `order_counter`, `webhook_dedup`) | Dùng `list_tables` / `get_advisors` trước khi đổi cấu trúc; ưu tiên `apply_migration` hơn `execute_sql` |
| **Sepay** | Sinh mã VietQR và bắn webhook khi khách chuyển khoản | URL webhook cấu hình trên trang quản trị Sepay, **không nằm trong mã** |
| **Vercel** | Nơi trang chạy thật | `.vercel/` đã gitignore |
| **OpenRouter** | Mô hình cho chatbot | Khoá trong `.env.local`, không commit |
| **SMTP** | Gửi email tự động (Gmail, Resend, SendGrid, Brevo…) | Người dùng chọn nhà cung cấp ở bước `/biz-email-setup` |

> Kết nối Supabase hiện đang ở **cấp phiên làm việc** (connector claude.ai), không phải `.mcp.json` cấp dự án. Nếu cần cố định vào một dự án Supabase riêng, tạo `.mcp.json` ở gốc vault và ghi rõ project ref.

**Hai nơi chứa khoá, đừng lẫn:**

| File | Dùng cho | Ví dụ biến |
|---|---|---|
| `.env` ở **gốc vault** | Skill nghiên cứu chạy trong vault | `APIFY_TOKEN`, `FIRECRAWL_API_KEY` |
| `.env.local` trong `output/<slug>/landing-page/` | Website Next.js | `SUPABASE_*`, `OPENROUTER_API_KEY`, `SMTP_*` |

Cả hai đều đã nằm trong `.gitignore` (`.env`, `.env.*`, `output/`). Không commit, không dán khoá vào note.

### 8f. Tài liệu kỹ thuật

Ba sơ đồ thuật toán nằm ở [[_MOC Landing Page & Thanh Toán]] trong `04. Resources/Landing Page & Thanh Toán/`:

- **Landing Page & Supabase** — toàn bộ luồng thanh toán và webhook, vòng đời trường `status` (`pending` 7 ngày → `paid` 90 ngày → `expired` tự dọn bằng pg_cron). Đọc trước khi sửa bất cứ thứ gì liên quan đơn hàng.
- **Hệ thống affiliate** — cách gán đơn theo last-touch và cách tính hoa hồng.
- **Cấp license sản phẩm số** — ví dụ đầy đủ một hệ thống cấp mã bản quyền.
