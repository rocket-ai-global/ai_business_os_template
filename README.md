# AI Business OS — Khoá Chuyển Giao

Hệ điều hành kinh doanh chạy bằng AI, đóng gói để chuyển giao cho doanh nghiệp.

**Bắt đầu:** mở [`00. Bắt Đầu Từ Đây/00 — Bạn Đang Cầm Gì.md`](00.%20Bắt%20Đầu%20Từ%20Đây/00%20—%20Bạn%20Đang%20Cầm%20Gì.md)

---

## Cấu trúc

| Thư mục | Là gì | Dung lượng |
|---|---|---|
| **00. Bắt Đầu Từ Đây** | Bạn đang cầm gì · đi thứ tự nào · team nhỏ vận hành ra sao · cẩm nang kiến trúc · diễn mẫu một CEO dùng thật · ba ngành thử khung + ba vòng Kaizen | 6 file |
| **10. Hệ Điều Hành** | Vault Obsidian copy về máy là chạy, 35 skill bật sẵn, có sẵn mẫu pipeline và hồ sơ khách | ~17 MB |
| **20. Khung Vận Hành A-Z** | 12 bước từ định vị tới cải tiến, mỗi bước có cổng "Xong" | 13 file |
| **30. Thư Viện Skill** | 282 trợ lý AI, 16 nhóm chức năng (kể cả xưởng video AI), mô tả tiếng Việt toàn bộ | ~7 MB |
| **40. Bài Mẫu — Công Ty Demo** | Doanh nghiệp mẫu đã dựng đủ hệ thống (dữ liệu hư cấu) | 49 tài liệu |
| **50. Triển Khai 90 Ngày** | Lộ trình 8 tuần, checklist nghiệm thu 40 mục, biên bản bàn giao | 3 file |

## Ba lớp — đừng lẫn lộn

- **Hệ điều hành** (10) là *cái máy*. Cài một lần, chạy mãi.
- **Thư viện skill** (30) là *dụng cụ*. Lấy ra dùng khi cần.
- **Khung A–Z và bài mẫu** (20, 40) là *hướng dẫn sử dụng*. Đọc khi bí.

## Nguyên tắc thiết kế

**Thư mục xếp theo tầng bàn giao, không theo phòng ban.** Phòng ban là lớp *chỉ mục* nằm bên trong thư viện skill (16 nhóm chức năng), không phải lớp thư mục gốc. Lý do: một khoá chuyển giao cần *thứ tự*, mà cây phòng ban thì không có thứ tự.

**Một việc — một skill.** 17 skill trùng lặp giữa ba bộ nguồn đã gộp về 16 skill chuẩn; bản bị gộp lưu tại `references/`, không mất gì.

**Cắt để bớt nhiễu.** Thư viện gốc có 561 skill. Đã loại 282 skill không phục vụ 12 bước cho một SME Việt Nam bình thường — bất động sản, nhà hàng, phi lợi nhuận, sàn thương mại, dây chuyền video cần API trả phí, và các mẫu pháp lý theo luật Mỹ/EU. Số bị loại nằm ở `../_Skill Đã Loại (không bàn giao)/`, xoá được khi đã chắc chắn.

**Mọi thứ tiếng Việt.** Toàn bộ 282 skill có tên và mô tả tiếng Việt. File `CLAUDE.md` trong vault bắt buộc Claude trả lời và tạo file bằng tiếng Việt, kể cả khi skill viết bằng tiếng Anh.

**Bật ít, dùng sâu.** 35 skill bật sẵn phủ khoảng 80% việc hằng ngày. 218 skill còn lại nằm trong kho, bật khi cần. Bật quá nhiều làm AI chậm và kém chính xác.

## Cần gì để chạy

Obsidian (miễn phí) · Claude Code · một tài khoản Claude có trả phí · một người trong công ty chịu trách nhiệm chính.

Chi tiết: `10. Hệ Điều Hành/00 — Hướng Dẫn Cài Đặt.md`

## Lưu ý về bài mẫu

Toàn bộ tên công ty, tên người, tên miền và số liệu trong `40. Bài Mẫu — Công Ty Demo/` là **dữ liệu hư cấu**. Giá trị của bộ này nằm ở cấu trúc và cách lập luận, không nằm ở con số. Mỗi tài liệu đều có banner cảnh báo ở đầu file.
