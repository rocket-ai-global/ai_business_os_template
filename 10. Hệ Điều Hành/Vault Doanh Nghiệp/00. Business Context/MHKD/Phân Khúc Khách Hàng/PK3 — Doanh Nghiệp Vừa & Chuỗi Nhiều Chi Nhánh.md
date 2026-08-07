---
tags: [identity, customer-segment]
created: 2026-08-07
up:
  - "[[_MHKD Rocket Agent — Tổng Quan]]"
---

# 🥉 PK3 — Doanh Nghiệp Vừa & Chuỗi Nhiều Chi Nhánh

## 1. Tóm tắt 3 câu

Doanh nghiệp 50–300 nhân sự, nhiều chi nhánh hoặc nhiều phòng ban, đã có ERP/CRM và có ngân sách công nghệ riêng — họ mua **dự án số hoá**, không mua công cụ. Vai trò trong mô hình: **ít thương vụ nhưng dòng tiền lớn**, một hợp đồng nuôi được đội trong nhiều tháng, và một cái tên trong danh mục khách hàng mở được nhiều cánh cửa sau đó. Ưu tiên **dài hạn** — không nên đi săn chủ động cho tới khi đã có ít nhất 3 case study PK1 cùng ngành, vì phân khúc này mua bằng bằng chứng chứ không mua bằng lời hứa.

## 2. Chân dung (persona)

> ⚠️ Persona do AI dựng, chưa dựa trên khách thật.

### Persona A — Chị Hương, giám đốc vận hành chuỗi 12 cửa hàng bán lẻ

- **Hoàn cảnh:** 180 nhân sự, doanh thu ~250 tỷ đồng/năm, đã dùng phần mềm bán hàng và phần mềm kế toán nhưng chúng không nói chuyện với nhau.
- **Nỗi đau:** báo cáo hợp nhất 12 cửa hàng mất 3 ngày mỗi tháng, làm bằng tay. Chính sách khuyến mãi mỗi cửa hàng hiểu một kiểu.
- **Vai trò:** người khởi xướng và người sẽ chịu trách nhiệm nếu dự án thất bại — nên chị **sợ rủi ro hơn là ham lợi ích**.
- **Điều kiện mua:** có hồ sơ năng lực, có khách tham chiếu gọi được, có cam kết nghiệm thu theo mốc.

### Persona B — Anh Tuấn, giám đốc công nghệ / trưởng phòng CNTT

- **Hoàn cảnh:** quản 3–8 người, đang gánh cả hạ tầng lẫn phần mềm nội bộ.
- **Nỗi đau:** bị yêu cầu "làm AI" từ ban giám đốc mà không có người và không có thời gian.
- **Vai trò:** **người gác cổng kỹ thuật** — không quyết được mua, nhưng phủ quyết được. Nếu anh thấy giải pháp là hộp đen không kiểm soát nổi, dự án chết.
- **Điều kiện thông qua:** kiến trúc rõ ràng, dữ liệu đi đâu về đâu, đội anh tự vận hành được sau bàn giao.

## 3. Quy mô thị trường

| Tầng | Ước lượng | Ghi chú |
|---|---|---|
| TAM | ~15.000–25.000 doanh nghiệp | ⚠️ giả định. Phần doanh nghiệp vừa trong gần 1,1 triệu doanh nghiệp đang hoạt động — nhóm 50–300 nhân sự chiếm tỷ trọng nhỏ trong khối 98% nhỏ và vừa. |
| SAM | ~4.000–6.000 | Phần đã có nền tảng số đủ để tích hợp — đối chiếu tỷ lệ 16% dùng ERP/CRM mức trung bình trở lên ([VnEconomy](https://vneconomy.vn/muc-tieu-den-nam-2030-it-nhat-300000-doanh-nghiep-nho-va-vua-ung-dung-cong-nghe-so-va-ai.htm)). Lưu ý: doanh nghiệp lớn nắm 65% doanh thu thị trường AI doanh nghiệp Việt Nam — cạnh tranh ở đây có cả FPT và các nhà tích hợp lớn. |
| SOM (12–18 tháng) | **2–5 dự án** | ⚠️ giả định. Giá trị 100 triệu – 1 tỷ đồng/dự án → doanh thu 300 triệu – 3 tỷ đồng. Ít thương vụ nên **phương sai rất lớn** — không nên dựa vào phân khúc này để cân đối dòng tiền năm đầu. |

## 4. Jobs-to-be-done

**Functional:** hợp nhất dữ liệu rải rác ở nhiều hệ thống · tự động hoá luồng phê duyệt đang chạy bằng Zalo và Excel · có báo cáo đúng mà không cần người ngồi ghép · **chứng minh được tuân thủ luật dữ liệu cá nhân khi bị hỏi**.

**Emotional:** người đề xuất muốn **không bị mất mặt** vì một dự án công nghệ thất bại. Đây là động lực mạnh hơn mong muốn cải tiến.

**Social:** ban giám đốc muốn nói được với hội đồng quản trị và với đối tác rằng doanh nghiệp đã ứng dụng AI thật, không phải hô khẩu hiệu.

## 5. Pain points

- 🔴 **Dữ liệu rải rác, mỗi hệ thống một sự thật.** Ba báo cáo cùng một chỉ số ra ba con số.
- 🔴 **Quy trình phê duyệt chạy bằng Zalo và Excel** — không truy vết được ai duyệt cái gì lúc nào.
- 🟠 **Áp lực tuân thủ.** Luật Bảo vệ dữ liệu cá nhân 2025 và Nghị định 356/2025 hiệu lực từ 01/01/2026, quy định trách nhiệm trong **toàn bộ vòng đời** thu thập – xử lý – lưu trữ – chia sẻ dữ liệu ([Bộ Công an](https://bocongan.gov.vn/chinh-sach-phap-luat/bai-viet/luat-bao-ve-du-lieu-ca-nhan-chinh-thuc-co-hieu-luc-thi-hanh-tu-ngay-01-01-2026-1767186124)). Doanh nghiệp quy mô này bị soi kỹ hơn nhiều so với PK1.
- 🟠 **Đã từng thất bại với một dự án chuyển đổi số trước đó** — vết thương này quyết định cách họ mua.
- 🟡 Không đủ người nội bộ để vận hành cái vừa mua.

## 6. Gains

Một nguồn số liệu duy nhất · rút thời gian làm báo cáo từ ngày xuống phút · quy trình có nhật ký truy vết đầy đủ · đội nội bộ tự vận hành được sau bàn giao · hồ sơ tuân thủ sẵn sàng khi bị kiểm tra.

## 7. Hành vi mua & người ra quyết định

- **Ai quyết:** ban giám đốc, thường qua hội đồng có 3–5 người tham gia ý kiến.
- **Ai gác cổng:** giám đốc công nghệ / trưởng phòng CNTT — phủ quyết được.
- **Ai dùng:** nhân viên các phòng ban, đông và phân tán → **quản lý thay đổi quan trọng ngang phần kỹ thuật**.
- **Ai trả tiền:** công ty, theo mốc nghiệm thu, thường có công nợ 30–45 ngày sau mỗi mốc.
- **Chu kỳ mua:** ⚠️ ước **90–150 ngày**. Dài gấp ba PK1 — đây là lý do không lấy PK3 làm chuẩn cho tham số `chu-ky-ban-ngay` của hệ thống.
- **Ngân sách điển hình:** 100 triệu – 1 tỷ đồng cho dự án, cộng 12–18%/năm phí bảo trì sau nghiệm thu.

## 8. Offer & giá phù hợp

> ⚠️ Giá đề xuất, chưa chốt.

| Offer | Giá | Dòng doanh thu BMC |
|---|---|---|
| Khảo sát & lộ trình số hoá (2–4 tuần) | 30.000.000 – 60.000.000 đ | #5 — **luôn bán bước này trước, đừng báo giá trọn gói ngay** |
| Dự án triển khai theo mốc | 100.000.000 – 1.000.000.000 đ | #5 |
| Bảo trì & vận hành sau nghiệm thu | 12–18%/năm giá trị dự án | #6 |
| Đào tạo chuyển giao cho đội nội bộ | 15.000.000 – 50.000.000 đ/buổi | #4 |

**Vì sao phải bán bước khảo sát trước:** nó biến một quyết định 500 triệu đồng thành một quyết định 40 triệu đồng, hạ rào cản tâm lý; đồng thời cho Rocket Agent đủ thông tin để báo giá không lỗ. Báo giá trọn gói khi chưa khảo sát là cách nhanh nhất để nhận một dự án lỗ.

## 9. Kênh tiếp cận ưu tiên

1. **Giới thiệu từ khách PK1 cùng ngành** — đường vào tự nhiên và rẻ nhất.
2. **Hiệp hội doanh nghiệp, VCCI, Sở KH&CN, chương trình Đề án 433** — bảo chứng thay cho hồ sơ năng lực còn mỏng.
3. **Đối tác tích hợp phần mềm nghiệp vụ** (MISA, KiotViet, Sapo…) — họ đã có sẵn quan hệ ở tầng này.
4. **LinkedIn + hội thảo chuyên đề** — chạm tầng giám đốc vận hành và giám đốc công nghệ.
5. **Không dùng:** quảng cáo Facebook, TikTok. Sai tầng người.

## 10. CAC ước tính & trần CAC

⚠️ Chưa đo.

- **CAC ước tính: 40.000.000 – 100.000.000 đ/dự án** — chủ yếu là thời gian của người giỏi nhất trong công ty bỏ vào tiền bán hàng (khảo sát sơ bộ, làm đề xuất, họp nhiều vòng, có thể tham gia mời thầu).
- **Doanh thu trung bình/dự án:** ước 300.000.000 đ + bảo trì 45.000.000 đ/năm.
- **Biên lợi nhuận gộp giả định 40%** (thấp hơn PK1 vì tuỳ biến nhiều) → lợi nhuận gộp ~120.000.000 đ.
- **Trần CAC đề xuất: 40.000.000 đ.** Tức CAC ước tính **đang chạm hoặc vượt trần** — đây là cảnh báo thật: nếu đi săn PK3 quá sớm, chi phí bán hàng ăn hết lợi nhuận.
- **Hệ quả:** chỉ theo đuổi PK3 khi lead đến từ **giới thiệu** (CAC gần bằng 0) hoặc khi giá trị dự án trên 300 triệu đồng.

## 11. LTV

⚠️ Chưa đo. Ước lượng làm mốc: một khách PK3 giữ được thường sinh ra dự án tiếp theo sau 12–18 tháng, cộng phí bảo trì đều đặn. Doanh thu vòng đời 3 năm ước **500.000.000 – 1.500.000.000 đ**.

Giá trị lớn nhất của khách PK3 đầu tiên **không phải là tiền**, mà là **quyền được nhắc tên trong hồ sơ năng lực**. Nên cân nhắc giảm giá mạnh cho 1–2 khách đầu để đổi lấy quyền công bố case study — nhưng phải ghi rõ trong hợp đồng, không thoả thuận miệng.

## 12. Phản đối & cách trả lời

| # | Phản đối | Cách trả lời |
|---|---|---|
| 1 | "Công ty các bạn còn nhỏ, làm sao đảm bảo dự án đi đến cùng?" | Phản đối thật nhất và khó nhất. Trả lời bằng cấu trúc: chia mốc nhỏ, mỗi mốc nghiệm thu và thanh toán riêng, bàn giao mã nguồn và tài liệu ở từng mốc. Rủi ro của khách bị chặn ở từng mốc, không dồn vào cuối. |
| 2 | "Dữ liệu khách hàng của chúng tôi có được đưa ra nước ngoài không?" | [[GT4 — Triển Khai AI Đúng Luật Dữ Liệu]]: phương án lưu trữ trong nước, hợp đồng xử lý dữ liệu, nhật ký truy vết, quy trình xử lý khi có sự cố. |
| 3 | "Chúng tôi đã thất bại với một dự án tương tự trước đây." | Hỏi cho ra **thất bại ở khâu nào** — thường là do không ai dùng sau khi bàn giao. Đề xuất gắn thanh toán mốc cuối với **tỷ lệ sử dụng thật**, không phải với việc bàn giao xong. |
| 4 | "Đội IT của chúng tôi tự làm được." | Không phủ nhận. Đề xuất mô hình làm cùng: Rocket Agent dựng khung và chuyển giao, đội khách vận hành. Biến người gác cổng thành đồng minh thay vì đối thủ. |
| 5 | "Giá cao hơn báo giá bên kia." | So bằng phạm vi công việc, không so bằng tổng số. Thường bên rẻ hơn không tính phần tích hợp dữ liệu và phần quản lý thay đổi — hai phần chiếm phần lớn công sức thật. |

## 13. Tín hiệu lead chất lượng

Có ngân sách công nghệ được duyệt trong năm · người liên hệ là giám đốc vận hành hoặc giám đốc công nghệ chứ không phải nhân viên đi hỏi giá · **chấp nhận trả tiền cho bước khảo sát** — tín hiệu mạnh nhất · đã nêu được một quy trình cụ thể đang đau chứ không nói chung chung "muốn ứng dụng AI" · có người nội bộ được phân công làm đầu mối.

## 14. Rủi ro riêng của phân khúc

- 🔴 **Phình phạm vi công việc.** Dự án ký 300 triệu, làm ra 600 triệu công sức. Rủi ro số một của mọi công ty dịch vụ. Chặn bằng phạm vi viết rõ và quy trình thay đổi yêu cầu có tính phí.
- 🔴 **Chiếm hết nguồn lực đội.** Một dự án PK3 hút hết kỹ sư trong 3 tháng, PK1 bị bỏ đói, doanh thu đều đặn ngừng tăng. **Đây là lý do PK3 xếp ưu tiên thứ ba, không phải vì nó ít tiền.**
- 🟠 **Công nợ kéo dài.** Nghiệm thu chậm, thanh toán chậm — chu kỳ tiền mặt có thể lên 5–6 tháng.
- 🟠 **Người gác cổng phủ quyết.** Mất nhiều tháng bán cho ban giám đốc rồi chết ở vòng kỹ thuật.
- 🟡 **Cạnh tranh với nhà tích hợp lớn** đã có hồ sơ năng lực dày và quan hệ sẵn.
- 🟡 **Không ai dùng sau bàn giao** — dự án "thành công" trên giấy nhưng không có bảo trì năm sau.

## 15. KPI theo dõi

| Chỉ số | Vì sao đo |
|---|---|
| Tỷ lệ bán được **bước khảo sát** trên số cơ hội tiếp cận | Cổng lọc quan trọng nhất |
| Tỷ lệ khảo sát chuyển thành dự án | Đo chất lượng khâu khảo sát |
| **Chênh lệch giữa công sức dự toán và công sức thực tế** | Cảnh báo sớm phình phạm vi |
| Số ngày từ nghiệm thu tới nhận tiền | Sức khoẻ dòng tiền |
| Tỷ lệ ký bảo trì sau nghiệm thu | Đo dự án có thực sự được dùng không |
| Số case study được phép công bố | Tài sản mở cửa cho thương vụ sau |

## 🔗 Kết nối với

- [[_MHKD Rocket Agent — Tổng Quan]]
- [[GT2 — Số Hoá Quy Trình Vận Hành]] — giá trị cốt lõi chính cho phân khúc này
- [[GT4 — Triển Khai AI Đúng Luật Dữ Liệu]] — tiêu chí loại của phân khúc này
- [[PK1 — SME Có Đội Bán Hàng & CSKH]] — nguồn giới thiệu vào PK3
- [[Business Model Canvas — Rocket Agent]]
