# Hướng dẫn cài đặt (30 phút)

## Bạn sắp cài gì

**`Vault Doanh Nghiệp/`** — đây là phần mềm thật. Một thư mục chứa toàn bộ dữ liệu doanh nghiệp của bạn, mở bằng Obsidian, điều khiển bằng Claude.

Dung lượng khoảng 17 MB. Copy về máy là chạy, không cần cài đặt phức tạp.

---

## Bước 1 — Cài Obsidian (5 phút)

1. Tải tại [obsidian.md](https://obsidian.md) — miễn phí, có bản Windows và macOS.
2. Cài như phần mềm bình thường.

Obsidian là chỗ bạn **nhìn và sửa** dữ liệu. Nó không cần internet, dữ liệu nằm trên máy bạn.

## Bước 2 — Copy vault về máy (2 phút)

Copy nguyên thư mục `Vault Doanh Nghiệp/` sang chỗ bạn muốn lưu lâu dài.

Gợi ý vị trí:

- Windows: `D:\Cong-Ty\Vault Doanh Nghiệp`
- macOS: `~/Documents/Cong-Ty/Vault Doanh Nghiệp`

> [!warning] Đừng để trong thư mục Downloads
> Downloads là nơi dễ bị dọn nhầm. Đây là toàn bộ dữ liệu doanh nghiệp của bạn.

**Đổi tên thư mục** thành tên công ty bạn nếu muốn. Không ảnh hưởng gì.

## Bước 3 — Mở vault trong Obsidian (2 phút)

1. Mở Obsidian → **Open folder as vault**
2. Chọn thư mục vừa copy
3. Obsidian hỏi có tin tưởng plugin không → chọn **Trust author and enable plugins**

Nếu thấy cây thư mục `00. Business Context/`, `01. Inbox/`, `02. Projects/`… là xong.

## Bước 4 — Cài Claude Code (10 phút)

Đây là phần AI. Làm theo hướng dẫn chính thức tại [claude.com/claude-code](https://claude.com/claude-code).

Sau khi cài xong, mở terminal (Windows: PowerShell · macOS: Terminal) và trỏ vào thư mục vault:

```
cd "đường/dẫn/tới/Vault Doanh Nghiệp"
claude
```

Claude sẽ tự đọc file `CLAUDE.md` trong vault — đó là bộ quy tắc bắt buộc, gồm cả quy tắc **luôn trả lời bằng tiếng Việt**.

## Bước 5 — Kiểm tra (5 phút)

Gõ vào Claude:

```
/mo-hinh-kinh-doanh
```

**Đúng:** Claude bắt đầu hỏi bạn về mô hình kinh doanh, bằng tiếng Việt.

**Sai:** Claude không nhận lệnh → kiểm tra bạn có đang đứng đúng trong thư mục vault không (`pwd` trên macOS, `cd` trên Windows).

## Bước 6 — Sao lưu (5 phút, đừng bỏ qua)

Chọn một trong hai:

- **Đơn giản:** để vault trong thư mục Google Drive hoặc OneDrive đã đồng bộ.
- **Chuẩn hơn:** dùng Git, đẩy lên repo riêng tư. Vault đã có sẵn file `.gitignore`.

> [!danger] Không sao lưu = mất trắng
> Đây là dữ liệu doanh nghiệp, không phải file tạm. Làm ngay bước này.

---

## Có gì bên trong vault

```
Vault Doanh Nghiệp/
├─ CLAUDE.md                    ← quy tắc bắt buộc, Claude đọc đầu tiên
├─ Vault SME — Hướng Dẫn.md     ← kiến trúc chi tiết
├─ .claude/skills/              ← 30 trợ lý AI đã bật sẵn
├─ 00. Business Context/        ← HỒ SƠ DOANH NGHIỆP — điền trước tiên
├─ 01. Inbox/                   ← ghi chú thô, cuối ngày dọn về 0
├─ 02. Projects/                ← việc CÓ deadline
├─ 03. Areas/                   ← vận hành hằng ngày (content + số liệu)
├─ 04. Resources/               ← nghiên cứu, mẫu, playbook tái dùng
├─ 05. Archive/                 ← đã đóng, không xoá
├─ People/ Companies/           ← khách, đối tác, đối thủ thật
├─ Meetings/ Decisions/         ← biên bản, quyết định
├─ Daily/ Nhật Ký CEO/          ← nhật ký công việc, nhật ký cá nhân
└─ MOC/                         ← mục lục sống
```

**Quy tắc vàng:** vault này dành cho **một công ty duy nhất**. Đừng tạo thư mục công ty con. Một công ty được phép có nhiều dòng sản phẩm và nhiều phân khúc — mỗi thứ là một file riêng trong cùng `00. Business Context/`.

## Bật thêm skill

34 skill cốt lõi đã bật sẵn. Muốn bật thêm trong số 218 skill còn lại:

1. Tra skill cần dùng trong `30. Thư Viện Skill/00 — Bảng Tra Toàn Bộ Skill.md`
2. Copy thư mục `30. Thư Viện Skill/_Kho Skill/<mã-skill>/` vào `Vault Doanh Nghiệp/.claude/skills/`
3. Khởi động lại Claude

> [!tip] Giữ dưới 60 skill
> Mỗi skill bật lên đều chiếm bộ nhớ ngữ cảnh của Claude. Bật quá nhiều làm AI chậm và kém chính xác. Bật khi cần, tắt khi xong.

## Hỏng thì làm gì

| Triệu chứng | Cách xử lý |
|---|---|
| Claude trả lời bằng tiếng Anh | Kiểm tra `CLAUDE.md` còn trong vault không. Nhắc: "trả lời bằng tiếng Việt" |
| Gõ `/tên-skill` không nhận | Chưa đứng trong thư mục vault, hoặc skill chưa được bật |
| Obsidian không thấy plugin | Settings → Community plugins → bật **Restricted mode: off** |
| Claude nói thiếu ngữ cảnh doanh nghiệp | Đúng — chạy `/mo-hinh-kinh-doanh` rồi `/hoan-tat-business-context` |
| Claude bịa số liệu | Nhắc nó đọc `CLAUDE.md` mục 5. Không có dữ liệu thì phải nói không có |

---

→ Cài xong rồi? Sang [[00 — Bản Đồ A-Z]] để bắt đầu Bước 01.
