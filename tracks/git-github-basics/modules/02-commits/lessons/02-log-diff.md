---
uid: 01a23670-ff7a-7fcd-bc20-435479453026
slug: log-diff
title: "Xem lại lịch sử: log, diff, show"
estimatedMinutes: 25
objectives:
  - "Xem danh sách commit bằng git log"
  - "Biết hash là gì và dùng nó để chỉ một commit"
  - "Xem thay đổi chưa commit và thay đổi của một commit bằng git diff, git show"
prerequisites:
  - git-github-basics/commits/first-commit
authors: [github:TienNHM]
terms: [log, hash, diff]
---

# Xem lại lịch sử: log, diff, show

Lưu mốc chỉ có ích khi xem lại được. Bài này dùng repo `portfolio` ở [bài trước](01-first-commit.md), đang có 2 commit.

## 1. Danh sách commit: `git log`

```bash
git log
```

```text
commit 32a8c37e1b0d9f6a2c7e4b5d8f1a0c3e6b9d2f45 (HEAD -> main)
Author: Nguyễn Văn An <email-github-cua-ban@example.com>
Date:   Wed Dec 2 17:11:00 2026 +0700

    Thêm dòng giới thiệu

commit 3f8d6548f7c7a31612757f326abd932870e51332
Author: Nguyễn Văn An <email-github-cua-ban@example.com>
Date:   Wed Dec 2 17:05:12 2026 +0700

    Thêm trang chủ
```

**Đọc hiểu:**

- `log` nghĩa là *nhật ký*. Commit **mới nhất ở trên**.
- Mỗi commit có tác giả (lấy từ `git config`), thời gian, lời nhắn.
- `(HEAD -> main)`: bạn đang đứng ở commit này, trên nhánh `main`. [Chương 3](../../03-branches/lessons/01-branches.md) giải thích `HEAD`.
- Lịch sử dài thì Git mở trình xem từng trang: bấm `Space` để xuống, **`q` để thoát**.

## 2. Hash: tên của một commit

Chuỗi dài sau chữ `commit` là **hash** (*mã băm*): 40 ký tự Git tính ra từ nội dung commit. Không có hai commit nào trùng hash, nên hash là **tên duy nhất** của commit. Thường chỉ cần 7 ký tự đầu (`3f8d654`) là đủ để Git hiểu.

Bản gọn, mỗi commit một dòng:

```bash
git log --oneline
```

```text
32a8c37 Thêm dòng giới thiệu
3f8d654 Thêm trang chủ
```

**Đọc hiểu:** `--oneline` (*một dòng*): hash ngắn và lời nhắn. Đây là cách xem nhanh nhất; lời nhắn rõ ràng thì đọc là hiểu dự án đã đi qua những bước nào ([bài 3](03-gitignore-messages.md)).

## 3. Thay đổi chưa commit: `git diff`

Sửa `index.html`, thêm một dòng:

```html
<p>Thích lập trình web và cầu lông</p>
```

```bash
git diff
```

```text
diff --git a/index.html b/index.html
index 9433e74..b1c2d3e 100644
--- a/index.html
+++ b/index.html
@@ -1,2 +1,3 @@
 <h1>Xin chào, mình là An</h1>
 <p>Sinh viên năm nhất HCMUTE</p>
+<p>Thích lập trình web và cầu lông</p>
```

**Đọc hiểu:**

- `diff` là viết tắt của *difference*, nghĩa là *sự khác nhau*.
- `--- a/` là bản cũ (commit gần nhất), `+++ b/` là bản mới (file đang sửa).
- `@@ -1,2 +1,3 @@`: đoạn bắt đầu ở dòng 1; bản cũ có 2 dòng, bản mới có 3 dòng.
- Dòng bắt đầu bằng `+` là **thêm**, `-` là **xóa**, dấu cách là không đổi. Sửa một dòng hiện thành một dòng `-` và một dòng `+`.

`git diff` chỉ so **working directory với khu stage**. Đã `git add` rồi thì `git diff` trống trơn; lúc đó dùng:

```bash
git add index.html
git diff --staged
```

**Đọc hiểu:** `--staged` so khu stage với commit gần nhất, tức là "commit sắp tạo sẽ chứa gì". Xem xong thì commit:

```bash
git commit -m "Thêm sở thích"
```

| Lệnh | So sánh | Dùng khi |
| --- | --- | --- |
| `git diff` | working directory ↔ stage | "Mình đã sửa gì mà chưa add?" |
| `git diff --staged` | stage ↔ commit gần nhất | "Commit sắp tạo có gì?" |
| `git show <hash>` | một commit ↔ commit trước nó | "Commit đó đã đổi gì?" |

## 4. Một commit đã đổi gì: `git show`

```bash
git show 3f8d654
```

**Đọc hiểu:** in thông tin commit `3f8d654` (như `git log`) và diff của nó. Thay `3f8d654` bằng hash trong `git log --oneline` của **bạn**. Không ghi hash thì Git hiện commit mới nhất.

## 5. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "`git diff` trống nghĩa là không có gì thay đổi" | Có thể bạn đã `add` rồi. Thử `git diff --staged` |
| "Kẹt trong màn hình `git log`, phải tắt terminal" | Bấm `q` |
| "Phải gõ đủ 40 ký tự hash" | 7 ký tự đầu là đủ |

## 6. Ngoài thực tế

Khi sản phẩm có lỗi, lập trình viên mở `git log --oneline` tìm commit khả nghi, rồi `git show` xem nó đã sửa gì. Trên GitHub, mỗi commit có trang riêng hiện đúng diff này, với dòng thêm màu xanh và dòng xóa màu đỏ. Đó cũng là thứ người review đọc khi xem pull request ([chương 5](../../05-pull-requests/lessons/01-issue-pr.md)): họ đọc diff, không đọc cả file.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `fatal: ambiguous argument '3f8d654'` | Hash đó không có trong repo của bạn. Lấy hash từ `git log --oneline` của chính bạn |
| Tiếng Việt trong `git log` hiện thành `<E1><BA>…` | Dùng `git --no-pager log --oneline`: in thẳng ra terminal, không qua trình xem từng trang. Hoặc xem lịch sử trên GitHub ở [chương 4](../../04-github/lessons/01-push.md) |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- `git log` / `git log --oneline` liệt kê commit, mới nhất ở trên; bấm `q` để thoát.
- Hash là tên duy nhất của commit; 7 ký tự đầu là đủ.
- `git diff` (chưa add), `git diff --staged` (đã add), `git show <hash>` (một commit): dòng `+` là thêm, `-` là xóa.
