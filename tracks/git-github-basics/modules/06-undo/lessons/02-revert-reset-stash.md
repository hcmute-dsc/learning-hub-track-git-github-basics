---
uid: 01a23675-7fab-7f84-8bc5-4ff6bad4040e
slug: revert-reset-stash
title: "Hoàn lại commit và cất tạm: revert, reset --soft, stash"
estimatedMinutes: 35
objectives:
  - "Hoàn lại một commit đã push bằng git revert"
  - "Gỡ commit chưa push mà vẫn giữ thay đổi bằng git reset --soft"
  - "Cất tạm việc đang dở bằng git stash để chuyển nhánh"
prerequisites:
  - git-github-basics/undo/restore-amend
authors: [github:TienNHM]
terms: [revert, reset, stash]
---

# Hoàn lại commit và cất tạm: revert, reset --soft, stash

Bài trước sửa được commit **vừa tạo**. Bài này lo các commit cũ hơn, và việc đang làm dở mà phải chuyển nhánh gấp.

## 1. Hoàn lại commit đã push: `git revert`

Bạn đã push commit "Đổi màu nền sang đỏ" và cả nhóm thấy nó xấu. Commit đó đã lên GitHub, nên không xóa được khỏi lịch sử chung. Thay vào đó, tạo một commit **làm ngược lại** nó:

```bash
git log --oneline -3
```

```text
f96ca94 Đổi màu nền sang đỏ
2f4eee4 Thêm trang sở thích
1e54bd4 Thêm trang dự án
```

```bash
git revert --no-edit f96ca94
```

```text
[main 30779c0] Revert "Đổi màu nền sang đỏ"
 1 file changed, 1 deletion(-)
```

**Đọc hiểu:**

- **Revert** (*hoàn lại*): tạo commit mới `Revert "…"` có diff ngược với commit được chọn. Dòng nào commit kia thêm thì commit mới xóa, và ngược lại.
- Lịch sử cũ **giữ nguyên**: commit "Đổi màu nền sang đỏ" vẫn còn, chỉ có thêm một commit hoàn lại nó. Vì không viết lại lịch sử nên **an toàn với commit đã push**. Push như bình thường bằng `git push`.
- `--no-edit`: dùng lời nhắn có sẵn. Bỏ cờ này thì Git mở editor để bạn sửa lời nhắn.
- `HEAD` nghĩa là commit mới nhất, nên `git revert HEAD` hoàn lại commit vừa tạo.

## 2. Gỡ commit chưa push, giữ thay đổi: `git reset --soft`

Bạn vừa tạo 2 commit nhỏ "sửa", "sửa tiếp" trên máy, **chưa push**, và muốn gộp lại thành một commit có lời nhắn đàng hoàng:

```bash
git reset --soft HEAD~2
git status
```

```text
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   index.html
```

```bash
git commit -m "Thêm phần kỹ năng vào trang chủ"
```

**Đọc hiểu:**

- **Reset** (*đặt lại*): dời nhãn nhánh lùi về một commit cũ hơn. `HEAD~2` nghĩa là "lùi 2 commit tính từ HEAD"; `HEAD~1` là commit ngay trước.
- `--soft`: thay đổi của các commit bị gỡ **vẫn nằm trong khu stage**, không mất dòng nào. Bạn chỉ việc commit lại.
- Giống amend, reset **viết lại lịch sử**: **chỉ dùng với commit chưa push**.
- Bạn sẽ gặp `git reset --hard` trên mạng. Nó **xóa luôn thay đổi**, không lấy lại được. Track cơ bản không dùng nó.

## 3. Cất tạm việc đang dở: `git stash`

Bạn đang sửa dở `index.html` trên nhánh `them-ky-nang`, thì cần chuyển sang `main` sửa gấp một lỗi. Việc đang dở chưa đáng commit, và `git switch` báo `Your local changes … would be overwritten`. Cất nó đi:

```bash
git stash
```

```text
Saved working directory and index state WIP on them-ky-nang: 2f4eee4 Thêm trang sở thích
```

**Đọc hiểu:** **Stash** (*cất tạm*): lấy mọi thay đổi chưa commit của file đang được theo dõi ra khỏi thư mục và cất vào một ngăn riêng. `git status` giờ sạch, chuyển nhánh thoải mái. `WIP` = *work in progress*, việc đang làm.

Sửa lỗi xong, quay lại và lấy ra:

```bash
git switch them-ky-nang
git stash list
git stash pop
```

```text
stash@{0}: WIP on them-ky-nang: 2f4eee4 Thêm trang sở thích
```

**Đọc hiểu:** `git stash list` liệt kê những gì đang cất. `git stash pop` lấy cái mới nhất ra lại thư mục và xóa nó khỏi ngăn. File mới (untracked) không được cất trừ khi dùng `git stash -u`.

## 4. Bản đồ chọn lệnh

```mermaid
flowchart TD
  Q{"Muốn bỏ cái gì?"} --> A["Thay đổi chưa commit"]
  Q --> B["Commit"]
  A --> A1["Bỏ hẳn: git restore"]
  A --> A2["Cất tạm: git stash"]
  B --> P{"Đã push chưa?"}
  P -- "Rồi" --> R["git revert"]
  P -- "Chưa" --> N["Commit vừa tạo: git commit --amend<br/>Nhiều commit: git reset --soft"]
```

| Lệnh | Viết lại lịch sử | Mất thay đổi | Dùng với commit đã push |
| --- | --- | --- | --- |
| `git restore` | Không | **Có** (chưa commit) | — |
| `git commit --amend` | Có | Không | Không |
| `git revert` | Không | Không | **Có** |
| `git reset --soft` | Có | Không | Không |
| `git stash` | Không | Không (cất tạm) | — |

## 5. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Revert là xóa commit" | Revert **thêm** commit ngược lại; commit cũ vẫn trong lịch sử |
| "Reset an toàn vì có `--soft`" | `--soft` giữ thay đổi, nhưng vẫn viết lại lịch sử. Commit đã push thì đừng reset |
| "Stash xong quên luôn cũng được" | Stash không gắn với nhánh nào và dễ quên. `git stash list` thường xuyên, `pop` khi quay lại |
| "Trên mạng bảo `git push --force` là xong" | Ép push ghi đè lịch sử trên GitHub, có thể xóa commit của người khác. Hỏi mentor trước |

## 6. Ngoài thực tế

Khi bản đang chạy có lỗi do một PR vừa merge, nhóm thường **revert** commit đó (GitHub có nút **Revert** ngay trên trang PR đã merge, tạo sẵn một PR hoàn lại), rồi sửa kỹ ở nhánh khác. Reset và amend chỉ dùng cho việc dọn dẹp trên máy trước khi push. `stash` là lệnh hay dùng khi bị gọi đi sửa lỗi gấp giữa chừng.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Revert báo `CONFLICT` | Commit sau đó đã sửa cùng dòng. Sửa như [chương 3](../../03-branches/lessons/02-merge-conflict.md#5-sửa-conflict) rồi `git revert --continue`; hoặc `git revert --abort` để hủy |
| `No stash entries found.` khi `pop` | Không có gì đang cất. Kiểm tra bằng `git stash list` |
| `stash pop` báo conflict | File đã đổi từ lúc cất. Sửa conflict như [chương 3](../../03-branches/lessons/02-merge-conflict.md#5-sửa-conflict); stash vẫn còn trong ngăn, xóa bằng `git stash drop` khi xong |
| Lỡ reset mà muốn quay lại | `git reflog` liệt kê mọi vị trí HEAD từng đứng. Nhắn mentor kèm kết quả lệnh này, đừng thử lung tung |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Đã push: `git revert <hash>` tạo commit ngược lại, không viết lại lịch sử.
- Chưa push: `git reset --soft HEAD~n` gỡ n commit, thay đổi vẫn nằm trong stage để commit lại.
- Việc đang dở: `git stash` cất đi, `git stash pop` lấy ra.
