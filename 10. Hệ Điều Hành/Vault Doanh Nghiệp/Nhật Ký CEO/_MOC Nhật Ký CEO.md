---
tags: [moc, ceo]
type: moc
---

# _MOC Nhật Ký CEO

> Nhật ký cá nhân của người sáng lập. **Khác với `Daily/`** — chỗ kia ghi việc, chỗ này ghi suy nghĩ.

---

## Vì sao thư mục này tồn tại

Kênh tiếp cận số 3 của [[PK1 — SME Có Đội Bán Hàng & CSKH]] là **nội dung của founder trên Facebook cá nhân + LinkedIn**, với lý do đã ghi trong canvas:

> *Chủ SME Việt mua từ người, không mua từ logo.*

Nội dung cá nhân chỉ hay khi có **chuyện thật** và **quan điểm riêng**. Không ai bịa ra được hai thứ đó — phải ghi lại lúc nó xảy ra.

## 🔒 Quy tắc riêng tư — bắt buộc

Mỗi mục ghi phải có trường `rieng_tu` trong frontmatter:

```yaml
rieng_tu: yes    # AI KHÔNG được dùng cho bất kỳ nội dung nào
rieng_tu: no     # AI được phép dùng làm nguyên liệu content
```

**Mặc định là `yes`.** Không ghi trường này thì AI phải coi như `yes`.

## Ba thẻ để AI tìm nguyên liệu

Gắn vào đoạn nào đáng dùng:

| Thẻ | Dùng cho |
|---|---|
| `#hat-giong-content` | Ý tưởng thô có thể thành bài |
| `#cau-chuyen` | Chuyện thật đã xảy ra, có nhân vật, có tình huống |
| `#quan-diem` | Điều mình tin mà số đông không tin |

AI ưu tiên ba thẻ này khi viết nội dung thương hiệu cá nhân — và **chỉ trong mục có `rieng_tu: no`**.

## Đặt tên

`YYYY-MM-DD.md` hoặc `YYYY-MM-DD — [Chủ đề].md`

Dùng [[[Mẫu] Nhật Ký CEO]].

## 🔗 Kết nối với

- [[[Mẫu] Chân Dung CEO]] — hồ sơ thương hiệu cá nhân
- [[Brand Voice — Giọng Thương Hiệu]] mục 7 — giọng cá nhân khác giọng công ty
- [[_MOC Brand & Content]]
- [[MOC Tổng — Bản Đồ Vault]]
