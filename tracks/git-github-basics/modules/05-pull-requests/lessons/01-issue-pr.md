---
uid: 01a23675-7fa8-76af-af19-53094cfc8f4c
slug: issue-pr
title: "Issue và pull request"
estimatedMinutes: 40
objectives:
  - "Tạo issue để ghi một việc cần làm"
  - "Push một nhánh và mở pull request liên kết issue"
  - "Merge pull request trên GitHub và cập nhật main trên máy"
prerequisites:
  - git-github-basics/github/clone-pull-readme
authors: [github:TienNHM]
terms: [issue, pull request]
---

# Issue và pull request

[Chương 3](../../03-branches/lessons/01-branches.md) bạn tạo nhánh rồi merge trên máy. Khi làm nhóm, người ta không merge thẳng như vậy: họ mở **pull request** để người khác xem trước. Bài này đi đủ một vòng trên repo `portfolio` của chính bạn.

## 1. Vòng làm việc nhóm

```mermaid
flowchart LR
  I["Issue<br/>ghi việc cần làm"] --> B["Nhánh mới<br/>git switch -c"]
  B --> C["Commit + push<br/>git push -u"]
  C --> P["Pull request<br/>đề nghị gộp"]
  P --> R["Review<br/>góp ý, sửa"]
  R --> M["Merge vào main<br/>issue tự đóng"]
  M --> L["git pull<br/>trên máy"]
```

Mỗi ô là một bước, mũi tên là thứ tự. Bài này làm mọi bước, trừ review ([bài sau](02-review-fork.md)).

## 2. Ghi việc bằng issue

**Issue** (*vấn đề*) là một mục trên GitHub ghi một việc cần làm hoặc một lỗi. Cả nhóm thấy được, bàn được, và biết ai đang làm.

Trên trang repo `portfolio`: tab **Issues → New issue**.

- **Title:** `Thêm trang dự án`
- **Description:** `Trang projects.html liệt kê 2–3 bài tập mình đã làm, có link tới index.html.`
- Bấm **Create**. GitHub đặt số cho issue, ví dụ **#1**. Nhớ số này.

Không thấy tab Issues? Vào **Settings → General → Features**, tick **Issues**.

## 3. Làm trên nhánh rồi push nhánh

Trên máy, luôn bắt đầu từ `main` mới nhất:

```bash
git switch main
git pull
git switch -c them-trang-du-an
```

Tạo `projects.html`, rồi:

```bash
git add projects.html
git commit -m "Thêm trang dự án"
git push -u origin them-trang-du-an
```

```text
remote: Create a pull request for 'them-trang-du-an' on GitHub by visiting:
remote:      https://github.com/an-nguyen/portfolio/pull/new/them-trang-du-an
 * [new branch]      them-trang-du-an -> them-trang-du-an
```

**Đọc hiểu:**

- Lần này push **nhánh mới**, không phải `main`. `-u` nối nhánh trên máy với nhánh cùng tên trên GitHub.
- GitHub in sẵn link để mở pull request: dòng `remote:` là lời nhắn từ GitHub.

## 4. Mở pull request

**Pull request** (*yêu cầu kéo*, tức là *đề nghị gộp*), gọi tắt là **PR**: bạn đề nghị gộp nhánh của mình vào `main`, kèm chỗ để mọi người xem diff và góp ý.

Mở link GitHub vừa in (hoặc vào repo, bấm **Compare & pull request** ở dải vàng).

- **base: main ← compare: them-trang-du-an**: gộp nhánh bên phải vào nhánh bên trái.
- **Title:** `Thêm trang dự án`.
- **Description:** dòng đầu ghi `Closes #1` (thay `1` bằng số issue của bạn), rồi 1–2 câu: làm gì, kiểm tra thế nào.

```markdown
Closes #1

Thêm projects.html với 2 bài tập và link về trang chủ. Đã mở thử bằng trình duyệt.
```

Bấm **Create pull request**.

**Đọc hiểu:**

- `Closes #1`: khi PR được merge, GitHub **tự đóng** issue #1. Dùng được `Fixes #1`, `Resolves #1` với cùng tác dụng.
- Tab **Files changed** của PR hiện đúng diff bạn đã học ở [chương 2](../../02-commits/lessons/02-log-diff.md). Người review đọc ở đây.

## 5. Merge trên GitHub

Repo của mình thì bạn tự merge được. Kéo xuống cuối PR, bấm **Merge pull request** → **Confirm merge**. Có nút **Delete branch** thì bấm luôn: nhánh đã gộp xong.

Kiểm tra: issue #1 giờ có nhãn **Closed**, kèm dòng "closed this as completed in #2".

## 6. Cập nhật máy

Merge xảy ra trên GitHub, nên `main` trên máy chưa có commit đó:

```bash
git switch main
git pull
git branch -d them-trang-du-an
```

**Đọc hiểu:** `git pull` kéo commit gộp về; nhánh trên máy đã gộp xong nên xóa được bằng `-d`.

| | Merge trên máy (chương 3) | Merge qua PR (bài này) |
| --- | --- | --- |
| Ai xem trước | Không ai | Người review, và CI nếu có |
| Lịch sử bàn bạc | Không có | Bình luận, review lưu lại trên PR |
| Liên kết việc | Không | `Closes #n` tự đóng issue |
| Dùng khi | Thử nghiệm một mình | Mọi thay đổi vào `main` khi làm nhóm |

## 7. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "PR là gửi file cho người khác" | PR là đề nghị gộp **một nhánh** đã push. Phải push nhánh trước |
| "Mở PR xong không được sửa nữa" | Commit thêm và `git push` lên cùng nhánh: PR tự cập nhật |
| "Viết `#1` ở tiêu đề là đủ để đóng issue" | Phải có từ khóa: `Closes #1` (trong mô tả PR hoặc lời nhắn commit) |
| "Merge xong trên GitHub là máy cũng có" | Phải `git pull` trên máy |

## 8. Ngoài thực tế

Đây đúng là quy trình của nhóm phần mềm và của các repo Learning Hub trong CLB: mỗi việc một issue, một nhánh, một PR có `Closes #n`. Thường `main` được **khóa**: không ai push thẳng được, mọi thay đổi phải qua PR có ít nhất một người duyệt. Bỏ bước PR thì lỗi lọt thẳng vào bản đang chạy và không ai biết ai đã sửa gì, vì sao.

## 9. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Không thấy nút **Compare & pull request** | Nhánh chưa push. Chạy `git push -u origin <tên-nhánh>`, hoặc vào tab **Pull requests → New pull request** và chọn nhánh |
| PR báo "This branch has conflicts that must be resolved" | Trên máy: `git switch <nhánh>`, `git pull origin main`, sửa conflict như [chương 3](../../03-branches/lessons/02-merge-conflict.md#5-sửa-conflict), commit, `git push` |
| Issue không tự đóng sau merge | Thiếu `Closes #n`, hoặc PR không merge vào nhánh mặc định (`main`). Đóng tay bằng nút **Close issue** |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Vòng làm nhóm: issue → nhánh → commit, push nhánh → PR có `Closes #n` → review → merge → `git pull`.
- PR gộp nhánh **compare** vào nhánh **base**; push thêm commit thì PR tự cập nhật.
- Merge trên GitHub xong nhớ `git pull` và xóa nhánh trên máy.
