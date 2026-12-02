Làm các bước dưới đây **một lần**, trước bài học đầu tiên. Mất khoảng 20 phút. [Bài 2 của chương 1](../modules/01-getting-started/lessons/02-setup-config.md) giải thích từng lệnh ở đây; chưa hiểu thì cứ làm theo, đọc bài sau.

## 1. Chuẩn bị chung

**Terminal.** Trên Windows, track này dùng **PowerShell** (mở Start, gõ "PowerShell"). macOS và Linux dùng **Terminal**. Lệnh nào khác nhau giữa các hệ điều hành, bài học hiện thành tab **Windows / macOS / Linux**: chọn tab đúng máy bạn rồi chép lệnh.

**Tài khoản GitHub.** Đăng ký ở [github.com/signup](https://github.com/signup). Nên dùng email bạn đọc thường xuyên, và đặt tên đăng nhập nghiêm túc (nhà tuyển dụng sẽ thấy nó). Tham gia **Discord của CLB** để hỏi bài.

**Editor.** Nên cài [Visual Studio Code](https://code.visualstudio.com/) (VS Code). Editor nào cũng được, miễn là bạn mở và sửa được file.

## 2. Cài Git

```powershell os=windows
winget install --id Git.Git -e --source winget
```

```bash os=macos
xcode-select --install
```

```bash os=linux
sudo apt update && sudo apt install -y git
```

**Đọc hiểu:**

- **Windows:** `winget` là trình cài phần mềm có sẵn trên Windows 10/11. Không có `winget` thì tải [Git for Windows](https://git-scm.com/download/win) và giữ các lựa chọn mặc định. Cài xong, **đóng và mở lại PowerShell**.
- **macOS:** lệnh cài bộ công cụ dòng lệnh của Apple, trong đó có Git. Một hộp thoại hiện ra, bấm **Install**.
- **Linux (Ubuntu, Debian):** `apt` là trình cài gói; `sudo` chạy lệnh với quyền quản trị nên sẽ hỏi mật khẩu máy. Fedora dùng `sudo dnf install git`.

## 3. Khai báo tên, email và nhánh mặc định

Git ghi tên và email vào **mỗi** commit. Thiếu thì commit báo lỗi `Author identity unknown`. Dùng **email của tài khoản GitHub**, để GitHub nhận ra commit là của bạn:

```bash
git config --global user.name "Nguyễn Văn An"
git config --global user.email "email-github-cua-ban@example.com"
git config --global init.defaultBranch main
```

Lệnh thứ ba đặt tên nhánh đầu tiên của repo mới là `main`, giống GitHub ([bài chương 3](../modules/03-branches/lessons/01-branches.md) giải thích nhánh là gì).

Không muốn lộ email thật trong lịch sử công khai? Vào GitHub → **Settings → Emails**, bật **Keep my email addresses private**, rồi dùng email dạng `12345678+ten@users.noreply.github.com` mà trang đó hiện ra.

## 4. Tự kiểm tra

```bash
git --version
git config --global --list
```

Thấy `git version 2.x` (từ 2.40 trở lên là tốt), và các dòng `user.name=…`, `user.email=…`, `init.defaultbranch=main` là xong.

## 5. Đăng nhập GitHub trên máy (trước chương 4)

Để `git push` lên GitHub, máy cần được GitHub cho phép. GitHub **không nhận mật khẩu tài khoản** khi push; cách dễ nhất là đăng nhập qua trình duyệt một lần, máy nhớ cho các lần sau.

- **Windows:** không cần cài thêm. Git for Windows có sẵn **Git Credential Manager**: lần `git push` đầu tiên hiện cửa sổ "Sign in with your browser", bấm vào, đăng nhập GitHub, bấm **Authorize** là xong.
- **macOS, Linux:** cài **GitHub CLI** (`gh`) rồi đăng nhập:

```bash os=macos
brew install gh
gh auth login
```

```bash os=linux
sudo apt install -y gh
gh auth login
```

**Đọc hiểu:**

- macOS cần [Homebrew](https://brew.sh/) để có lệnh `brew`. Chưa có thì cài theo trang đó trước, hoặc tải gói `gh` ở [cli.github.com](https://cli.github.com/).
- `gh auth login` hỏi vài câu. Chọn: **GitHub.com** → **HTTPS** → **Yes** (cho Git dùng tài khoản này) → **Login with a web browser**. Terminal in một mã 8 ký tự; trình duyệt mở ra, dán mã đó vào và bấm **Authorize**.
- Kiểm tra: `gh auth status` in `Logged in to github.com account <tên của bạn>`.

## 6. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `git : The term 'git' is not recognized` (Windows) | Đóng hết cửa sổ PowerShell rồi mở lại. Vẫn lỗi thì cài lại Git for Windows bằng file tải về |
| `git: command not found` (macOS, Linux) | Chạy lại lệnh cài ở [mục 2](#2-cài-git), rồi mở Terminal mới |
| `winget` không có | Tải Git for Windows bằng link ở [mục 2](#2-cài-git) |
| `Author identity unknown` khi commit | Chạy hai lệnh `git config` đầu tiên ở [mục 3](#3-khai-báo-tên-email-và-nhánh-mặc-định) |
| `Support for password authentication was removed` khi push | Bạn đã gõ mật khẩu GitHub. Làm lại [mục 5](#5-đăng-nhập-github-trên-máy-trước-chương-4) để đăng nhập qua trình duyệt |
| `sudo: apt: command not found` | Máy không phải Ubuntu/Debian. Fedora: `sudo dnf install gh`; bản khác xem [cli.github.com](https://cli.github.com/) |
| Lỗi khác, hoặc chưa hiểu | Hỏi mentor, xem [mục 7](#7-hỏi-ở-đâu) |

## 7. Hỏi ở đâu

**Không có câu hỏi nào là ngớ ngẩn.** Mentor viết track này vì muốn bạn hỏi. Câu bạn đang thắc mắc, chắc chắn có người khác cũng đang thắc mắc.

- **Hỏi chung:** kênh Discord của track trên server CLB. Hỏi ở đây thì người khác cũng học được từ câu trả lời.
- **Hỏi riêng:** ngại hỏi trước mọi người thì nhắn riêng (DM) cho mentor trên Discord: **@TienNHM**. Hỏi riêng cũng hoàn toàn bình thường.
- **Sau khi nộp bài:** trả lời ngay trong mục "Trao đổi với mentor" dưới nhận xét của bài.

Mọi người trong CLB theo [Quy tắc ứng xử](https://github.com/hcmute-dsc/.github/blob/master/CODE_OF_CONDUCT.md): không ai được chê câu hỏi của bạn, và câu hỏi riêng được giữ kín. Bị đối xử không đúng thì nhắn riêng Ban chủ nhiệm trên Discord.

Khi hỏi, gửi kèm: bạn đang ở bài nào, lệnh đã chạy, và ảnh chụp lỗi. Nếu ảnh có token GitHub (chuỗi bắt đầu bằng `ghp_` hay `github_pat_`) thì **che phần đó** trước khi gửi.
