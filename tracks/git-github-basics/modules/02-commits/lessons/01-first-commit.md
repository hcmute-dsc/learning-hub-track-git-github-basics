---
uid: 01a23670-ff7a-719d-bb2e-c94e8ecb774d
slug: first-commit
title: "Commit đầu tiên: init, status, add, commit"
estimatedMinutes: 35
objectives:
  - "Tạo repository bằng git init"
  - "Đọc được git status và gọi đúng tên trạng thái của file"
  - "Đưa thay đổi vào khu stage và tạo commit"
prerequisites:
  - git-github-basics/getting-started/setup-config
authors: [github:TienNHM]
terms: [init, status, working directory, stage, untracked, modified]
---

# Commit đầu tiên: init, status, add, commit

Ta sẽ làm một trang web cá nhân nhỏ tên `portfolio` và lưu mốc đầu tiên của nó. Cả chương 2 và 3 dùng thư mục này, nên hãy làm theo trên máy.

## 1. Tạo thư mục và repository

Mở terminal, đi tới nơi bạn hay để bài (ví dụ `Documents`), rồi chạy:

```bash
mkdir portfolio
cd portfolio
git init
```

```text
Initialized empty Git repository in C:/Users/an/Documents/portfolio/.git/
```

**Đọc hiểu:**

- `mkdir` (*make directory*) tạo thư mục; `cd` (*change directory*) đi vào thư mục đó.
- `init` là viết tắt của *initialize*, nghĩa là *khởi tạo*. `git init` tạo thư mục ẩn `.git` bên trong `portfolio`. Từ giờ `portfolio` là một repository: Git lưu toàn bộ lịch sử trong `.git`.
- **Đừng sửa hay xóa `.git`.** Xóa nó là mất toàn bộ lịch sử, thư mục trở lại thành thư mục thường.
- Chỉ chạy `git init` **một lần** cho mỗi dự án, ở thư mục gốc của dự án.

## 2. Hỏi Git: "đang thế nào rồi?"

```bash
git status
```

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

**Đọc hiểu:** `status` nghĩa là *tình trạng*. Đây là lệnh bạn sẽ gõ nhiều nhất. Git trả lời: đang ở nhánh `main`, chưa có commit nào, chưa có gì để commit. **Không chắc chuyện gì đang xảy ra thì gõ `git status`.** Nó không thay đổi gì cả, chỉ báo tình trạng, và thường gợi ý luôn lệnh tiếp theo.

## 3. Ba khu vực của Git

Trước khi commit, cần hiểu thay đổi đi qua đâu. Git có ba khu vực:

```mermaid
flowchart LR
  W["Working directory<br/>(thư mục làm việc)"] -- "git add" --> S["Staging area<br/>(khu stage)"]
  S -- "git commit" --> R["Repository<br/>(lịch sử trong .git)"]
```

- **Working directory** (*thư mục làm việc*): các file bạn đang nhìn thấy và sửa trong editor.
- **Staging area**, hay **stage** (*sân khấu, khu chờ*): nơi bạn **chọn** những thay đổi sẽ vào commit tiếp theo.
- **Repository**: lịch sử các commit, nằm trong `.git`.

Ví dụ đời thường: chụp ảnh lớp. Working directory là cả lớp đang đứng lộn xộn. `git add` là gọi từng bạn lên **sân khấu**. `git commit` là bấm máy: chỉ người trên sân khấu có trong ảnh. Nhờ khu stage, bạn sửa 5 file nhưng có thể chỉ commit 2 file liên quan đến một việc.

## 4. Tạo file và theo dõi trạng thái

Tạo file `index.html` trong `portfolio` bằng VS Code (hoặc editor bất kỳ) với nội dung:

```html
<h1>Xin chào, mình là An</h1>
```

Rồi hỏi lại Git:

```bash
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	index.html

nothing added to commit but untracked files present (use "git add" to track)
```

**Đọc hiểu:** **untracked** nghĩa là *chưa được theo dõi*: file mới, Git thấy nó nhưng chưa từng lưu. Git cũng gợi ý: dùng `git add <file>` để đưa nó vào commit.

## 5. Đưa vào khu stage: `git add`

```bash
git add index.html
git status
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   index.html
```

**Đọc hiểu:**

- `git add index.html` đưa file vào khu stage. Dòng `Changes to be committed` (*thay đổi sẽ được commit*) liệt kê những gì đang trên sân khấu.
- `git add .` (dấu chấm = *thư mục hiện tại*) đưa **mọi** thay đổi vào stage. Tiện, nhưng dễ đưa nhầm file rác; [bài 3](03-gitignore-messages.md) dạy `.gitignore` để tránh.
- Trên Windows có thể thấy `warning: in the working copy of 'index.html', LF will be replaced by CRLF`. Đây là cảnh báo về ký tự xuống dòng giữa Windows và Linux, **không phải lỗi**, bỏ qua được.

## 6. Bấm máy: `git commit`

```bash
git commit -m "Thêm trang chủ"
```

```text
[main (root-commit) 3f8d654] Thêm trang chủ
 1 file changed, 1 insertion(+)
 create mode 100644 index.html
```

**Đọc hiểu:**

- `-m` (*message*, *lời nhắn*): câu mô tả commit, để trong ngoặc kép. Quên `-m` thì Git mở một editor để bạn gõ lời nhắn; xem mục ["Khi bị lỗi"](#10-khi-bị-lỗi).
- `root-commit`: commit đầu tiên của repo (*gốc*).
- `3f8d654`: 7 ký tự đầu của mã commit. Mã của bạn sẽ khác. Bài sau giải thích.
- `1 file changed, 1 insertion(+)`: 1 file đổi, thêm 1 dòng.

Gõ `git status` lần nữa: `nothing to commit, working tree clean`. Mọi thứ đã được lưu, thư mục "sạch".

## 7. Sửa file: trạng thái modified

Thêm một dòng vào `index.html`:

```html
<h1>Xin chào, mình là An</h1>
<p>Sinh viên năm nhất HCMUTE</p>
```

```bash
git status --short
```

```text
 M index.html
```

**Đọc hiểu:** `--short` in gọn, mỗi file một dòng. `M` là **modified** (*đã sửa đổi*): Git đang theo dõi file này và nó khác commit gần nhất. Lúc nãy file mới thì hiện `??` (untracked). Muốn lưu, lại `add` rồi `commit`:

```bash
git add index.html
git commit -m "Thêm dòng giới thiệu"
```

Vòng đời của một file tóm lại như sau:

```mermaid
stateDiagram-v2
  [*] --> Untracked: tạo file mới
  Untracked --> Staged: git add
  Modified --> Staged: git add
  Staged --> Committed: git commit
  Committed --> Modified: sửa file
```

## 8. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Sửa file rồi commit luôn" | Phải `git add` trước. Commit chỉ lấy những gì trong khu stage |
| "`add` một lần là Git tự theo dõi mọi thay đổi sau này" | Mỗi lần sửa xong muốn commit đều phải `add` lại |
| "Chạy `git init` ở mỗi thư mục con" | Chỉ một lần, ở thư mục gốc của dự án. Lỡ `git init` ở thư mục `Users` hay ổ `C:` thì xem ["Khi bị lỗi"](#10-khi-bị-lỗi) |
| "Commit một lần cuối khi làm xong đồ án" | Commit mỗi khi xong một việc nhỏ chạy được. Nhiều mốc nhỏ dễ quay lại hơn một mốc khổng lồ |

## 9. Ngoài thực tế

Lập trình viên commit nhiều lần mỗi ngày: sửa xong một lỗi, thêm xong một nút, đều là một commit. Trước khi commit, họ chạy `git status` để chắc không đưa nhầm file (mật khẩu, file tạm). Nhiều người chỉ `git add` từng file thay vì `git add .` vì lý do đó.

## 10. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `fatal: not a git repository` | Bạn đang ở ngoài repo. `cd` vào thư mục `portfolio`, hoặc chạy `git init` nếu chưa |
| `Author identity unknown` | Chưa khai báo tên, email: [chương 1, bài 2](../../01-getting-started/lessons/02-setup-config.md) |
| Quên `-m`, terminal hiện màn hình lạ có dấu `~` (editor Vim) | Gõ `i`, gõ lời nhắn, bấm `Esc`, gõ `:wq` rồi Enter. Lần sau nhớ `-m` |
| `git status` liệt kê hàng nghìn file lạ | Bạn lỡ `git init` ở thư mục quá lớn (như thư mục người dùng). Xóa thư mục `.git` **ở đó** (không phải trong dự án), rồi `git init` lại đúng chỗ. Không chắc thì hỏi mentor trước khi xóa |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- `git init` biến thư mục thành repository (tạo `.git`), một lần cho mỗi dự án.
- Thay đổi đi từ working directory → `git add` → khu stage → `git commit` → lịch sử.
- File có các trạng thái untracked (`??`), modified (`M`), staged, committed. `git status` cho biết file đang ở đâu.
