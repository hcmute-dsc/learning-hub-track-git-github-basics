---
uid: 01a23670-ff7b-7ce4-a2b4-a35bca42cfd4
slug: gitignore-messages
title: ".gitignore và lời nhắn commit tốt"
estimatedMinutes: 25
objectives:
  - "Dùng .gitignore để Git bỏ qua file rác và file bí mật"
  - "Viết lời nhắn commit ngắn, rõ, nói được việc đã làm"
  - "Chia công việc thành các commit nhỏ, mỗi commit một việc"
prerequisites:
  - git-github-basics/commits/log-diff
authors: [github:TienNHM]
terms: [.gitignore]
---

# .gitignore và lời nhắn commit tốt

Hai thói quen làm lịch sử repo dễ đọc và an toàn: không commit file rác, và đặt tên mốc cho rõ.

## 1. File nào không nên commit

| Loại file | Ví dụ | Vì sao không commit |
| --- | --- | --- |
| Thư viện tải về | `node_modules/`, `venv/` | Rất nặng, ai cũng tự tải lại được bằng một lệnh |
| File sinh ra khi build | `dist/`, `build/`, `*.class`, `__pycache__/` | Tạo lại được từ code |
| Bí mật | `.env`, file chứa mật khẩu, token | Lên GitHub công khai là **ai cũng đọc được** |
| File của máy hay editor | `.DS_Store`, `Thumbs.db`, `.vscode/` | Chỉ có nghĩa trên máy bạn |

## 2. Tạo `.gitignore`

**.gitignore** (*ignore* = *bỏ qua*) là một file chữ ở gốc repo, mỗi dòng là một mẫu tên file Git sẽ bỏ qua. Trong `portfolio`, tạo file tên đúng là `.gitignore` (có dấu chấm ở đầu, không có đuôi) với nội dung:

```text
# Thư viện và file build
node_modules/
dist/

# Bí mật
.env

# File của hệ điều hành
.DS_Store
Thumbs.db
```

**Đọc hiểu:**

- Dòng bắt đầu bằng `#` là chú thích.
- `node_modules/`: dấu `/` ở cuối nghĩa là cả thư mục.
- `*.log`: dấu `*` thay cho tên bất kỳ, tức mọi file đuôi `.log`.
- `.gitignore` là file bình thường, cũng phải `add` và `commit` để cả nhóm dùng chung.

Thử xem nó có tác dụng: tạo file `.env` với một dòng `API_KEY=thu-nghiem`, rồi:

```bash
git status --short
```

```text
?? .gitignore
```

**Đọc hiểu:** chỉ có `.gitignore` hiện ra; `.env` đã bị bỏ qua nên không có trong danh sách. Commit `.gitignore`:

```bash
git add .gitignore
git commit -m "Thêm .gitignore"
```

**Quan trọng:** `.gitignore` chỉ chặn file **chưa từng commit**. File đã commit rồi thì thêm vào `.gitignore` cũng không xóa nó khỏi lịch sử. Lỡ commit mật khẩu hay token thì coi như **đã lộ**: đổi mật khẩu, thu hồi token ngay, rồi báo mentor.

Không muốn tự viết? GitHub có sẵn mẫu cho từng ngôn ngữ ở [github/gitignore](https://github.com/github/gitignore), ví dụ `Node.gitignore`, `Python.gitignore`.

## 3. Lời nhắn commit tốt

`git log --oneline` là mục lục của dự án. So hai mục lục:

| Lời nhắn tệ | Lời nhắn tốt |
| --- | --- |
| `update` | `Thêm form đăng nhập` |
| `sửa` | `Sửa lỗi nút Gửi không bấm được trên điện thoại` |
| `asdfgh` | `Đổi màu nền trang chủ sang xanh nhạt` |
| `final` | `Thêm ảnh đại diện vào phần giới thiệu` |
| `sửa nhiều thứ` | (tách thành nhiều commit, mỗi cái một việc) |

Quy tắc đơn giản:

1. **Bắt đầu bằng động từ**: Thêm, Sửa, Xóa, Đổi, Tách.
2. **Ngắn**: dưới khoảng 70 ký tự, đọc một dòng là hiểu.
3. **Nói việc đã làm**, không nói file nào (diff đã cho biết file).
4. **Mỗi commit một việc.** Sửa lỗi và thêm tính năng là hai commit. Nhờ vậy khi cần bỏ một việc, bạn bỏ đúng một commit ([chương 6](../../06-undo/lessons/02-revert-reset-stash.md)).

Tiếng Việt hay tiếng Anh đều được, miễn cả nhóm thống nhất. Nhiều dự án mã nguồn mở dùng tiếng Anh dạng mệnh lệnh: `Add login form`, `Fix send button on mobile`.

## 4. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Thêm `.env` vào `.gitignore` là xóa được bí mật đã commit" | Không. Lịch sử vẫn giữ nó. Đổi bí mật ngay |
| "Đặt tên file là `gitignore.txt`" | Tên phải đúng là `.gitignore`. Trên Windows, bật **View → File name extensions** để thấy đuôi file thật |
| "Lời nhắn không quan trọng, chỉ mình đọc" | Ba tháng sau chính bạn sẽ đọc, và người review PR cũng đọc |

## 5. Ngoài thực tế

Repo mới trên GitHub có ô chọn mẫu `.gitignore` ngay lúc tạo. Ở công ty, commit lời nhắn mơ hồ như `update` thường bị nhắc trong review. Một số nhóm còn có quy ước riêng như `feat: …`, `fix: …` (Conventional Commits). Ở CLB, các repo Learning Hub dùng dạng `Khu vực: việc đã làm`, ví dụ `Web: thêm nút đăng xuất`.

## 6. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `.gitignore` không có tác dụng | Kiểm tra tên file (không có `.txt`), file nằm ở gốc repo, và file cần bỏ qua chưa từng commit |
| Lỡ commit `node_modules/` | Thêm vào `.gitignore`, rồi `git rm -r --cached node_modules` và commit. `--cached` chỉ bỏ khỏi Git, không xóa trên máy |
| Lỡ commit mật khẩu hay token | Đổi nó ngay, rồi nhắn riêng mentor. Đừng ngại: ai cũng từng gặp |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- `.gitignore` liệt kê file Git bỏ qua: thư viện, file build, bí mật, file của máy. Nó cũng phải được commit.
- `.gitignore` không xóa được thứ đã commit; bí mật đã commit là đã lộ.
- Lời nhắn commit: động từ đầu câu, ngắn, nói việc đã làm, mỗi commit một việc.
