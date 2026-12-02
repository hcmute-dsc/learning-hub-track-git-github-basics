---
uid: 01a23675-7fa5-7f17-b4b5-2ad02a19e0b0
slug: ssh
title: "(Tùy chọn) Đăng nhập GitHub bằng SSH"
estimatedMinutes: 25
objectives:
  - "So sánh HTTPS và SSH khi làm việc với GitHub"
  - "Tạo khóa SSH, thêm vào GitHub và clone bằng địa chỉ SSH"
prerequisites:
  - git-github-basics/github/clone-pull-readme
authors: [github:TienNHM]
terms: [SSH]
---

# (Tùy chọn) Đăng nhập GitHub bằng SSH

**Bài này không bắt buộc.** Cách đăng nhập qua trình duyệt (HTTPS) ở [bài 1](01-push.md) đủ dùng cho cả track. Đọc bài này khi bạn gặp hướng dẫn ghi `git@github.com:…`, hoặc khi máy ở phòng lab không mở được trình duyệt để đăng nhập.

## 1. HTTPS và SSH

| | HTTPS | SSH |
| --- | --- | --- |
| Địa chỉ repo | `https://github.com/an-nguyen/portfolio.git` | `git@github.com:an-nguyen/portfolio.git` |
| Đăng nhập bằng | Trình duyệt (Credential Manager, `gh`) | Cặp khóa trên máy |
| Cài đặt | Gần như không | Tạo khóa, dán khóa công khai lên GitHub |
| Hay dùng khi | Mới học, máy cá nhân | Máy chủ, người dùng lâu năm, mạng chặn đăng nhập trình duyệt |

**SSH** (*Secure Shell*, *vỏ an toàn*) dùng một **cặp khóa**: khóa **riêng** (private) nằm trên máy bạn và không bao giờ đưa cho ai; khóa **công khai** (public) bạn dán lên GitHub. Giống ổ khóa và chìa: bạn đưa GitHub cái ổ (public), giữ chìa (private). GitHub nhận ra máy bạn vì chỉ máy bạn có chìa mở được ổ đó.

## 2. Tạo khóa

```bash
ssh-keygen -t ed25519 -C "email-github-cua-ban@example.com"
```

**Đọc hiểu:**

- `ssh-keygen` (*key generator*, *tạo khóa*) có sẵn trên Windows 10/11, macOS và Linux.
- `-t ed25519`: loại khóa, ngắn và an toàn. `-C`: một ghi chú để nhận ra khóa, thường là email.
- Lệnh hỏi chỗ lưu: bấm Enter để giữ mặc định. Hỏi **passphrase** (mật khẩu cho khóa): nên đặt một cái; bấm Enter hai lần nếu muốn bỏ trống.
- Kết quả: hai file `id_ed25519` (khóa riêng, **không chia sẻ**) và `id_ed25519.pub` (khóa công khai) trong thư mục `.ssh` của người dùng.

## 3. Dán khóa công khai lên GitHub

In khóa công khai ra màn hình:

```powershell os=windows
Get-Content $HOME\.ssh\id_ed25519.pub
```

```bash os=macos,linux
cat ~/.ssh/id_ed25519.pub
```

**Đọc hiểu:** `Get-Content` (PowerShell) và `cat` (macOS, Linux) in nội dung file. Chép **cả dòng**, bắt đầu bằng `ssh-ed25519`. Đây là file `.pub`; **không bao giờ** chép file không có `.pub`.

Trên GitHub: **Settings → SSH and GPG keys → New SSH key**, đặt tên (ví dụ "Laptop của An"), dán vào ô **Key**, bấm **Add SSH key**.

## 4. Kiểm tra và dùng

```bash
ssh -T git@github.com
```

```text
Hi an-nguyen! You've successfully authenticated, but GitHub does not provide shell access.
```

**Đọc hiểu:** lần đầu, máy hỏi `Are you sure you want to continue connecting (yes/no)?`: gõ `yes`. Dòng `Hi <tên>!` là thành công; câu "does not provide shell access" là bình thường.

Từ giờ, clone bằng địa chỉ SSH (nút **Code → SSH** trên GitHub). Repo đã clone bằng HTTPS thì đổi địa chỉ:

```bash
git remote set-url origin git@github.com:<tên-của-bạn>/portfolio.git
```

## 5. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Gửi file `id_ed25519` cho bạn để dùng chung" | Đó là khóa **riêng**. Ai có nó là push được với tên bạn. Chỉ chia sẻ file `.pub` |
| "Đổi sang SSH thì phải clone lại" | Chỉ cần `git remote set-url` |

## 6. Ngoài thực tế

Máy chủ (VPS) thường kéo code bằng SSH vì không có trình duyệt. Mỗi máy nên có khóa riêng; mất laptop thì vào GitHub xóa đúng khóa của laptop đó là xong.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `Permission denied (publickey)` | Chưa dán khóa lên GitHub, dán nhầm file, hoặc dán vào tài khoản khác. Làm lại [mục 3](#3-dán-khóa-công-khai-lên-github) |
| `ssh: connect to host github.com port 22: Connection timed out` | Mạng (thường là wifi trường hay công ty) chặn cổng 22. Dùng HTTPS, hoặc hỏi mentor cách dùng cổng 443 |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)). **Đừng** gửi file khóa riêng cho ai, kể cả mentor |

## Tóm tắt

- HTTPS đăng nhập qua trình duyệt; SSH dùng cặp khóa. Cả hai đều push được.
- `ssh-keygen -t ed25519`, dán file `.pub` lên GitHub, kiểm tra bằng `ssh -T git@github.com`.
- Khóa riêng không bao giờ rời máy bạn.
