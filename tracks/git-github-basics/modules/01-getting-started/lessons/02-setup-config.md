---
uid: 01a2366e-6ebf-7d88-9daa-62d684915258
slug: setup-config
title: "Cài Git và khai báo bạn là ai"
estimatedMinutes: 25
objectives:
  - "Cài được Git và kiểm tra phiên bản"
  - "Khai báo tên, email và nhánh mặc định bằng git config"
  - "Đọc được cấu trúc một lệnh Git"
prerequisites:
  - git-github-basics/getting-started/why-git
authors: [github:TienNHM]
terms: [terminal, config]
---

# Cài Git và khai báo bạn là ai

Nếu đã làm theo tab [**Chuẩn bị máy**](../../../docs/setup.md) thì bài này giải thích lại từng lệnh bạn đã gõ. Chưa làm thì làm song song với bài này.

## 1. Mở terminal

Git dùng chủ yếu qua **terminal** (*thiết bị đầu cuối*): cửa sổ để gõ lệnh thay vì bấm chuột.

- **Windows:** mở Start, gõ **PowerShell**, Enter.
- **macOS:** mở **Terminal** (Cmd + Space, gõ "Terminal").
- **Linux:** Ctrl + Alt + T.

VS Code cũng có terminal ở trong: menu **Terminal → New Terminal**. Dùng cái nào cũng được.

## 2. Cài và kiểm tra Git

Cài theo [mục 2 của tab **Chuẩn bị máy**](../../../docs/setup.md#2-cài-git), rồi gõ:

```bash
git --version
```

```text
git version 2.52.0.windows.1
```

**Đọc hiểu:**

- Mọi lệnh Git đều bắt đầu bằng chữ `git`, sau đó là **tên lệnh con**, sau đó là các **cờ** (flag) bắt đầu bằng `-` hoặc `--`.
- `--version` là cờ hỏi phiên bản. Số của bạn có thể khác; từ 2.40 trở lên là đủ cho track này.

## 3. Khai báo tên và email

Mỗi commit ghi tên và email người tạo. Git chưa biết bạn là ai, nên phải khai báo một lần:

```bash
git config --global user.name "Nguyễn Văn An"
git config --global user.email "email-github-cua-ban@example.com"
```

**Đọc hiểu:**

- `config` là viết tắt của *configuration*, nghĩa là *cấu hình*. `git config` đọc và ghi các thiết lập của Git.
- `--global` (*toàn cục*): áp dụng cho mọi repo của bạn trên máy này. Không có `--global` thì thiết lập chỉ áp dụng cho repo đang đứng.
- `user.name`, `user.email`: tên thiết lập, dạng `nhóm.tên`. Giá trị có dấu cách thì phải để trong dấu ngoặc kép.
- Dùng **email của tài khoản GitHub**. Khi lên GitHub ([chương 4](../../04-github/lessons/01-push.md)), commit sẽ hiện ảnh đại diện của bạn và được tính vào ô xanh trên trang cá nhân.

Không muốn lộ email thật? [Tab **Chuẩn bị máy**, mục 3](../../../docs/setup.md#3-khai-báo-tên-email-và-nhánh-mặc-định) chỉ cách dùng email `…@users.noreply.github.com`.

## 4. Đặt tên nhánh mặc định là `main`

```bash
git config --global init.defaultBranch main
```

**Đọc hiểu:** repo mới tạo luôn có một nhánh đầu tiên. Bản Git cũ đặt tên nó là `master`; GitHub và hầu hết dự án hiện nay dùng `main`. Lệnh này cho hai bên trùng tên, đỡ nhầm ở [chương 4](../../04-github/lessons/01-push.md). Nhánh là gì thì [chương 3](../../03-branches/lessons/01-branches.md) giải thích, giờ chỉ cần nhớ "nhánh chính tên là `main`".

## 5. Xem lại cấu hình

```bash
git config --global --list
```

```text
user.name=Nguyễn Văn An
user.email=email-github-cua-ban@example.com
init.defaultbranch=main
```

**Đọc hiểu:** `--list` in mọi thiết lập trong phạm vi `--global`. Git không phân biệt hoa thường ở tên thiết lập, nên `defaultBranch` hiện thành `defaultbranch`. Gõ sai tên hay email thì chạy lại lệnh `git config` đó với giá trị đúng, giá trị mới đè giá trị cũ.

## 6. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Phải nhập mật khẩu GitHub ở đây" | `git config` chỉ ghi tên và email vào commit, không đăng nhập gì. Đăng nhập GitHub là [chương 4](../../04-github/lessons/01-push.md) |
| "Email nào cũng được" | Email khác email GitHub thì GitHub không nhận ra commit là của bạn |
| "Quên dấu ngoặc kép cũng không sao" | `git config --global user.name Nguyễn Văn An` chỉ lưu chữ "Nguyễn" |

## 7. Ngoài thực tế

Nhiều người dùng một máy cho cả việc ở trường và ở công ty. Họ đặt email cá nhân bằng `--global`, rồi trong repo của công ty chạy `git config user.email "ten@congty.com"` (không có `--global`) để commit ở đó mang email công ty. Ở CLB, bạn chỉ cần một cấu hình `--global`.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `git : The term 'git' is not recognized` / `command not found` | Git chưa cài, hoặc cài rồi mà chưa mở lại terminal. Đóng terminal, mở lại |
| `error: key does not contain a section` | Gõ thiếu dấu chấm: phải là `user.name`, không phải `username` |
| Tên hiện thành dấu `?` trên Windows | Bỏ qua: GitHub vẫn hiện đúng tiếng Việt. Muốn chắc thì dùng tên không dấu |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Lệnh Git có dạng `git <lệnh con> <cờ> <giá trị>`.
- `git config --global` khai báo một lần cho cả máy: `user.name`, `user.email`, `init.defaultBranch`.
- `git config --global --list` để xem lại; chạy lại lệnh để sửa.
