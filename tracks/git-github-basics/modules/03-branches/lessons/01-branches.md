---
uid: 01a23670-ff7f-732e-93b5-4235190502c6
slug: branches
title: "Nhánh là gì: branch, switch, HEAD"
estimatedMinutes: 30
objectives:
  - "Giải thích branch và HEAD bằng sơ đồ"
  - "Tạo nhánh, chuyển nhánh và commit trên nhánh mới"
  - "Biết vì sao làm việc mới trên nhánh riêng thay vì trên main"
prerequisites:
  - git-github-basics/commits/gitignore-messages
authors: [github:TienNHM]
terms: [branch, HEAD, switch]
---

# Nhánh là gì: branch, switch, HEAD

Bạn muốn thử thêm trang "Liên hệ" cho `portfolio`, nhưng không chắc có giữ lại không. Sửa thẳng trên bản đang chạy thì lỡ hỏng là phiền. **Nhánh** cho bạn một chỗ thử riêng.

## 1. Nhánh là một cái nhãn

**Branch** (*nhánh*) là một dòng lịch sử riêng. Bên trong Git, nhánh chỉ là **một cái nhãn trỏ vào một commit**. Mỗi lần bạn commit trên nhánh nào, nhãn của nhánh đó tự dời lên commit mới.

**HEAD** (*đầu*) là một con trỏ nữa, cho biết **bạn đang đứng ở nhánh nào**. Commit mới luôn được tạo nối tiếp chỗ HEAD đang trỏ.

Repo `portfolio` sau [chương 2](../../02-commits/lessons/01-first-commit.md) trông như sau (rút gọn còn 3 commit):

```mermaid
gitGraph
  commit id: "Thêm trang chủ"
  commit id: "Thêm dòng giới thiệu"
  commit id: "Thêm .gitignore"
```

Hiện giờ chỉ có nhánh `main`, nhãn `main` trỏ vào commit mới nhất, và HEAD trỏ vào `main`. Đó là ý nghĩa của `(HEAD -> main)` trong `git log`.

## 2. Xem các nhánh

```bash
git branch
```

```text
* main
```

**Đọc hiểu:** `git branch` liệt kê các nhánh. Dấu `*` đánh dấu nhánh đang đứng (chỗ HEAD trỏ).

## 3. Tạo nhánh và chuyển sang

```bash
git switch -c them-lien-he
```

```text
Switched to a new branch 'them-lien-he'
```

**Đọc hiểu:**

- `switch` nghĩa là *chuyển*. `git switch <tên>` chuyển sang một nhánh có sẵn.
- `-c` là *create* (*tạo*): tạo nhánh mới **từ chỗ đang đứng** rồi chuyển sang luôn.
- Tên nhánh: chữ thường, không dấu, nối bằng `-`, nói việc sẽ làm (`them-lien-he`, `sua-loi-menu`). Không dùng dấu cách.
- Tài liệu cũ hay dùng `git checkout -b them-lien-he`; nó làm cùng việc. `switch` mới hơn và dễ nhớ hơn.

Lúc này `main` và `them-lien-he` cùng trỏ vào một commit; HEAD trỏ vào `them-lien-he`.

## 4. Commit trên nhánh mới

Tạo file `contact.html`:

```html
<h1>Liên hệ</h1>
<p>Discord: an.nguyen</p>
```

```bash
git add contact.html
git commit -m "Thêm trang liên hệ"
```

Giờ lịch sử rẽ ra:

```mermaid
gitGraph
  commit id: "Thêm trang chủ"
  commit id: "Thêm dòng giới thiệu"
  commit id: "Thêm .gitignore"
  branch them-lien-he
  checkout them-lien-he
  commit id: "Thêm trang liên hệ"
```

**Đọc sơ đồ:** nhãn `them-lien-he` dời lên commit mới; `main` vẫn đứng yên ở "Thêm .gitignore".

## 5. Chuyển về main: file "biến mất"

```bash
git switch main
```

```text
Switched to branch 'main'
```

Mở thư mục `portfolio`: **`contact.html` không còn**. Đừng hoảng. Khi chuyển nhánh, Git đổi các file trong working directory thành đúng trạng thái của nhánh đó. `main` chưa có trang liên hệ, nên file không có. Chuyển lại `git switch them-lien-he` là file quay về.

| | Nhánh `main` | Nhánh `them-lien-he` |
| --- | --- | --- |
| Có `contact.html` | Không | Có |
| Commit mới nhất | Thêm .gitignore | Thêm trang liên hệ |
| Dùng để | Bản ổn định, đang chạy | Thử việc mới |

## 6. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Tạo nhánh là copy cả thư mục, tốn chỗ" | Nhánh chỉ là cái nhãn, tạo tức thì, gần như không tốn gì |
| "Chuyển nhánh làm mất file" | File vẫn nằm trong commit của nhánh kia. Chuyển lại là thấy |
| "Sửa file xong rồi mới tạo nhánh cũng như nhau" | Nên tạo nhánh **trước** khi bắt đầu sửa, để `main` luôn sạch |

## 7. Ngoài thực tế

Ở công ty và trong CLB, **không ai commit thẳng lên `main`**. Mỗi việc (một tính năng, một lỗi) có nhánh riêng, thường đặt tên theo việc và số issue như `feat/12-trang-lien-he`. Làm xong thì gộp vào `main` qua pull request ([chương 5](../../05-pull-requests/lessons/01-issue-pr.md)). Nhờ vậy `main` lúc nào cũng chạy được, và năm người làm năm việc cùng lúc không giẫm chân nhau.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `error: Your local changes to the following files would be overwritten by checkout` | Bạn có thay đổi chưa commit. Commit nó trước, rồi mới `switch` ([chương 6](../../06-undo/lessons/02-revert-reset-stash.md#3-cất-tạm-việc-đang-dở-git-stash) dạy cách cất tạm) |
| `fatal: a branch named 'them-lien-he' already exists` | Nhánh đã có. Bỏ `-c`: `git switch them-lien-he` |
| `fatal: invalid reference` | Gõ sai tên nhánh. Xem tên đúng bằng `git branch` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Branch là một nhãn trỏ vào commit; HEAD cho biết bạn đang đứng ở nhánh nào.
- `git branch` xem nhánh; `git switch -c <tên>` tạo và chuyển; `git switch <tên>` chuyển.
- Chuyển nhánh làm thư mục đổi theo nhánh đó. Làm việc mới trên nhánh riêng, giữ `main` sạch.
