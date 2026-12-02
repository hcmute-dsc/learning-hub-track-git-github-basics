---
uid: 01a23675-7fab-7764-86ff-5e0f8620c36e
slug: restore-amend
title: "Bỏ thay đổi và sửa commit vừa tạo: restore, amend"
estimatedMinutes: 25
objectives:
  - "Bỏ thay đổi chưa commit của một file bằng git restore"
  - "Đưa file ra khỏi khu stage bằng git restore --staged"
  - "Sửa lời nhắn hoặc thêm file quên vào commit gần nhất bằng git commit --amend"
prerequisites:
  - git-github-basics/pull-requests/review-fork
authors: [github:TienNHM]
terms: [restore, amend]
---

# Bỏ thay đổi và sửa commit vừa tạo: restore, amend

Sai là chuyện thường. Git có lệnh cho từng loại sai, và hầu hết đều **an toàn**. Bài này lo hai trường hợp hay gặp nhất: sửa hỏng file mà chưa commit, và commit xong mới thấy sai.

Nhắc lại ba khu vực ở [chương 2](../../02-commits/lessons/01-first-commit.md#3-ba-khu-vực-của-git), vì mỗi lệnh "sửa sai" tác động vào một khu:

```mermaid
flowchart LR
  W["Working directory"] -- "git add" --> S["Stage"]
  S -- "git commit" --> R["Lịch sử"]
  S -. "git restore --staged" .-> W
  R -. "git restore (lấy lại bản đã commit)" .-> W
```

Mũi tên liền là đường đi bình thường; mũi tên đứt là đường lùi bài này dạy.

## 1. Sửa hỏng file, muốn quay về bản đã commit

Bạn xóa nhầm nửa file `index.html`, chưa `add`:

```bash
git status --short
```

```text
 M index.html
```

```bash
git restore index.html
git status --short
```

**Đọc hiểu:**

- **Restore** (*khôi phục*): ghi đè file trong working directory bằng bản trong commit gần nhất. `git status --short` sau đó không in gì: file đã sạch.
- **Cẩn thận:** thay đổi chưa commit bị bỏ là **mất hẳn**, Git không giữ bản nào. Chỉ dùng khi chắc chắn không cần.
- `git restore .` khôi phục mọi file đã sửa trong thư mục.

## 2. Lỡ `add` nhầm file

Bạn `git add .` và đưa luôn file `ghi-chu.txt` vào khu stage, nhưng không muốn commit nó:

```bash
git restore --staged ghi-chu.txt
git status --short
```

```text
?? ghi-chu.txt
```

**Đọc hiểu:** `--staged` chỉ đưa file **ra khỏi khu stage**, nội dung file vẫn còn nguyên. File mới thì quay về trạng thái `??` (untracked). Đây là lệnh `git status` gợi ý ở dòng `(use "git restore --staged <file>..." to unstage)`.

## 3. Commit xong mới thấy sai: `--amend`

**Sai lời nhắn:**

```bash
git commit --amend -m "Thêm trang sở thích"
```

**Quên một file:**

```bash
git add style.css
git commit --amend --no-edit
```

**Đọc hiểu:**

- **Amend** (*sửa đổi bổ sung*): thay commit gần nhất bằng một commit mới gồm nội dung cũ, cộng những gì đang trong khu stage, với lời nhắn mới.
- `--no-edit`: giữ nguyên lời nhắn cũ.
- Commit sau khi amend có **hash mới**. Với Git, đây là một commit khác.

**Quy tắc vàng: chỉ amend commit chưa push.** Commit đã push thì người khác có thể đã lấy về. Amend xong push lên sẽ bị từ chối, và cố ép thì làm rối lịch sử của cả nhóm. Commit đã push thì dùng `git revert` ở [bài sau](02-revert-reset-stash.md).

## 4. Chọn lệnh nào

| Tình huống | Lệnh | Mất gì |
| --- | --- | --- |
| Sửa hỏng file, chưa add | `git restore <file>` | Thay đổi chưa commit của file đó |
| Add nhầm file | `git restore --staged <file>` | Không mất gì |
| Sai lời nhắn commit vừa tạo, chưa push | `git commit --amend -m "…"` | Không mất gì |
| Quên file trong commit vừa tạo, chưa push | `git add <file>` rồi `git commit --amend --no-edit` | Không mất gì |

## 5. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "`restore` lấy lại được thay đổi chưa commit đã bỏ" | Không. Đã restore là mất. Còn phân vân thì commit trước (hoặc `stash`, [bài sau](02-revert-reset-stash.md#3-cất-tạm-việc-đang-dở-git-stash)) |
| "`restore --staged` xóa file" | Chỉ bỏ khỏi khu stage, file vẫn nguyên |
| "Amend commit đã push cũng được" | Chỉ commit chưa push. Đã push thì `revert` |
| "Thấy hướng dẫn cũ ghi `git checkout -- file`, `git reset HEAD file`" | Đó là cách cũ cho cùng việc. `restore` mới hơn và rõ nghĩa hơn |

## 6. Ngoài thực tế

Lập trình viên dùng `--amend` hằng ngày cho commit trên máy, trước khi push: sửa lời nhắn, thêm file quên. Trong nhiều nhóm, nhánh đang mở PR của riêng bạn đôi khi được amend và push đè; nhưng **nhánh chung như `main` thì không ai làm vậy**. Ở mức cơ bản, hãy giữ quy tắc: đã push thì không amend.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `error: pathspec 'index.htm' did not match any file(s) known to git` | Sai tên file. Copy tên từ `git status` |
| `! [rejected] … (non-fast-forward)` sau khi amend | Bạn đã amend một commit đã push. Hỏi mentor trước khi làm gì thêm; **đừng** dùng `push --force` theo hướng dẫn trên mạng |
| Lỡ `restore` mất thay đổi | Git không giữ bản đó. VS Code có thể còn trong **Timeline** (cột trái, mục Timeline của file) hoặc Ctrl+Z nếu file còn mở |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- `git restore <file>`: bỏ thay đổi chưa commit (mất hẳn). `git restore --staged <file>`: đưa ra khỏi stage (không mất gì).
- `git commit --amend`: sửa commit gần nhất, chỉ khi chưa push.
- Không chắc thì `git status` trước: nó gợi ý đúng lệnh cho tình huống hiện tại.
