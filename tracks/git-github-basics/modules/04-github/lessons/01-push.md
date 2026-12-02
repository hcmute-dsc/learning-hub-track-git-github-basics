---
uid: 01a23675-7fa2-7731-a4c9-fbcbf78086ed
slug: push
title: "Tạo repo trên GitHub và push lần đầu"
estimatedMinutes: 35
objectives:
  - "Tạo một repository trống trên GitHub"
  - "Nối repo trên máy với GitHub bằng git remote"
  - "Đăng nhập và push commit lên GitHub"
prerequisites:
  - git-github-basics/branches/merge-conflict
authors: [github:TienNHM]
terms: [remote, origin, push]
---

# Tạo repo trên GitHub và push lần đầu

Đến giờ repo `portfolio` chỉ nằm trên máy bạn. Máy hỏng là mất hết, và bạn bè không xem được. Bài này đưa nó lên GitHub.

Cần làm trước: [mục 5 "Đăng nhập GitHub trên máy"](../../../docs/setup.md#5-đăng-nhập-github-trên-máy-trước-chương-4) ở tab **Chuẩn bị máy** (macOS, Linux). Windows không cần làm trước.

## 1. Máy bạn và GitHub

```mermaid
flowchart LR
  subgraph May["Máy bạn"]
    L["repo portfolio<br/>(main)"]
  end
  subgraph GH["GitHub"]
    R["repo an-nguyen/portfolio<br/>(origin/main)"]
  end
  L -- "git push" --> R
  R -- "git pull" --> L
```

Trên GitHub sẽ có **một bản nữa** của repo. Bản đó gọi là **remote** (*ở xa*). Hai bản không tự đồng bộ: bạn **push** (*đẩy*) commit từ máy lên, và **pull** (*kéo*) commit từ GitHub về ([bài sau](02-clone-pull-readme.md)).

## 2. Tạo repo trống trên GitHub

1. Vào [github.com/new](https://github.com/new).
2. **Repository name:** `portfolio`.
3. **Public** (công khai) để bạn bè và mentor xem được.
4. **Không** tick "Add a README file", **không** chọn `.gitignore` hay license. Repo trên máy đã có lịch sử; repo trên GitHub phải **trống** để nhận lịch sử đó.
5. Bấm **Create repository**.

GitHub hiện trang "Quick setup" với một địa chỉ dạng `https://github.com/<tên-của-bạn>/portfolio.git`. Bấm nút copy cạnh địa chỉ đó.

## 3. Nối repo trên máy với GitHub

Trong thư mục `portfolio`, thay `<tên-của-bạn>` bằng tên GitHub của bạn:

```bash
git remote add origin https://github.com/<tên-của-bạn>/portfolio.git
git remote -v
```

```text
origin	https://github.com/an-nguyen/portfolio.git (fetch)
origin	https://github.com/an-nguyen/portfolio.git (push)
```

**Đọc hiểu:**

- `git remote add <tên> <địa chỉ>`: ghi nhớ một remote. Lệnh này không gửi gì lên mạng, chỉ lưu địa chỉ vào `.git`.
- **origin** (*gốc*): tên mặc định của remote chính. Đặt tên khác cũng được, nhưng ai cũng dùng `origin`.
- `-v` (*verbose*, *nói chi tiết*): in địa chỉ của từng remote. Hai dòng `fetch` (lấy về) và `push` (đẩy lên) thường là một địa chỉ.

## 4. Push lần đầu

```bash
git push -u origin main
```

**Lần đầu**, Git cần biết bạn là ai trên GitHub:

- **Windows:** hiện cửa sổ **Connect to GitHub**. Bấm **Sign in with your browser**, đăng nhập GitHub trên trình duyệt, bấm nút **Authorize** màu xanh. Quay lại terminal.
- **macOS, Linux:** nếu đã `gh auth login` ở tab [**Chuẩn bị máy**](../../../docs/setup.md#5-đăng-nhập-github-trên-máy-trước-chương-4) thì không hỏi gì.

```text
Enumerating objects: 15, done.
Counting objects: 100% (15/15), done.
Writing objects: 100% (15/15), 1.42 KiB | 1.42 MiB/s, done.
To https://github.com/an-nguyen/portfolio.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

**Đọc hiểu:**

- `git push origin main`: đẩy nhánh `main` lên remote `origin`.
- `-u` (*upstream*, *nhánh phía trên*): ghi nhớ rằng `main` trên máy đi cặp với `main` trên GitHub (`origin/main`). Từ lần sau chỉ cần gõ `git push`.
- `* [new branch] main -> main`: trên GitHub vừa có nhánh `main`.

Tải lại trang repo trên GitHub: các file, lời nhắn commit, số commit đều hiện ra. Bấm vào số commit để xem lịch sử, bấm vào một commit để xem diff giống `git show`.

## 5. Từ giờ: commit rồi push

```bash
git add index.html
git commit -m "Thêm link GitHub vào trang chủ"
git push
```

**Đọc hiểu:** commit vẫn chỉ nằm trên máy cho tới khi bạn `push`. `git status` sau khi commit sẽ báo `Your branch is ahead of 'origin/main' by 1 commit`, nghĩa là máy có 1 commit GitHub chưa có.

## 6. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Commit là lên GitHub luôn" | Commit lưu trên máy. Phải `git push` |
| "Đăng nhập bằng mật khẩu GitHub trong terminal" | GitHub không nhận mật khẩu khi push. Dùng đăng nhập qua trình duyệt (Windows) hoặc `gh auth login` |
| "Tạo repo trên GitHub có sẵn README cho đẹp" | Repo GitHub có commit README thì lần push đầu bị từ chối vì hai lịch sử khác nhau. Tạo repo trống |
| "Repo public thì ai cũng sửa được" | Ai cũng **xem** được; chỉ bạn và người được mời mới push được |

## 7. Ngoài thực tế

Ở công ty, repo trên GitHub (hoặc GitLab) là **bản chính** của cả nhóm: CI chạy kiểm tra trên đó, máy chủ lấy code từ đó để chạy. Bản trên máy mỗi người chỉ là bản làm việc. Thói quen tốt: cuối mỗi buổi làm việc thì push, kể cả khi chưa xong, để máy hỏng không mất bài (push lên nhánh riêng, không phải `main`).

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `remote: Support for password authentication was removed` | Bạn gõ mật khẩu. Windows: mở **Credential Manager** của Windows, xóa mục `git:https://github.com`, push lại để hiện cửa sổ đăng nhập. macOS/Linux: chạy `gh auth login` |
| `error: remote origin already exists` | Đã `remote add` rồi. Sai địa chỉ thì sửa: `git remote set-url origin <địa chỉ đúng>` |
| `! [rejected] main -> main (fetch first)` | Repo trên GitHub có commit máy bạn chưa có (thường do tạo kèm README). Hỏi mentor cách gộp, hoặc xóa repo GitHub và tạo lại repo trống |
| `error: src refspec main does not match any` | Nhánh của bạn tên khác, thường là `master`. Xem bằng `git branch`, rồi push đúng tên: `git push -u origin master` |
| `Repository not found` | Sai tên tài khoản hoặc tên repo trong địa chỉ, hoặc đăng nhập nhầm tài khoản |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)). Che token nếu ảnh chụp có |

## Tóm tắt

- Remote là bản repo ở nơi khác; `origin` là tên mặc định của remote trên GitHub.
- `git remote add origin <địa chỉ>` một lần, rồi `git push -u origin main` lần đầu, `git push` các lần sau.
- Repo trên GitHub phải trống khi push lần đầu; đăng nhập qua trình duyệt, không qua mật khẩu.
