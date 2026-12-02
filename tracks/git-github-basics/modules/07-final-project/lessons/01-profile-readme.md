---
uid: 01a23675-7fad-7ca6-9e05-160d33100613
slug: profile-readme
title: "Profile README: trang giới thiệu bạn trên GitHub"
estimatedMinutes: 20
objectives:
  - "Biết Profile README là gì và vì sao nó quan trọng"
  - "Lên kế hoạch dự án cuối thành các issue nhỏ"
  - "Ôn lại cả vòng làm việc: issue, nhánh, commit, PR, merge"
prerequisites:
  - git-github-basics/undo/revert-reset-stash
authors: [github:TienNHM]
---

# Profile README: trang giới thiệu bạn trên GitHub

Dự án cuối dùng **mọi thứ** của track để làm một thứ bạn giữ lâu dài: trang giới thiệu bản thân trên GitHub. Bài này không có lệnh mới, chỉ hướng dẫn cách làm.

## 1. Profile README là gì

Khi bạn tạo một repo **trùng tên với tên tài khoản** (ví dụ tài khoản `an-nguyen` tạo repo `an-nguyen`), GitHub hiện `README.md` của repo đó ngay **trên đầu trang cá nhân** `github.com/an-nguyen`. Đó là Profile README.

Nhà tuyển dụng thực tập và bạn cùng CLB mở trang GitHub của bạn sẽ thấy nó đầu tiên. Một Profile README tốt trả lời được: bạn là ai, đang học gì, đã làm gì, liên hệ thế nào.

## 2. Nên viết gì

| Phần | Ví dụ | Markdown dùng |
| --- | --- | --- |
| Giới thiệu | "Mình là An, sinh viên năm nhất CNTT HCMUTE, thành viên HCMUTE DSC." | `#` tiêu đề, đoạn văn |
| Đang học | Git, HTML/CSS, SQL | `-` danh sách |
| Dự án | Link repo `portfolio` từ [chương 4](../../04-github/lessons/01-push.md) | `[chữ](link)` |
| Liên hệ | Link GitHub, LinkedIn (nếu có) | link |

**Không** ghi số điện thoại, địa chỉ nhà, mã số sinh viên hay email cá nhân lên trang công khai.

## 3. Làm theo quy trình nhóm

Dự án không chỉ chấm nội dung README, mà chấm **cách bạn làm**, giống làm việc trong nhóm thật:

```mermaid
flowchart LR
  A["Tạo repo<br/>tên = tên tài khoản"] --> B["Clone về máy<br/>.gitignore"]
  B --> C["Issue cho từng phần"]
  C --> D["Mỗi phần: nhánh → commit → PR → merge"]
  D --> E["git pull, làm phần tiếp"]
```

Gợi ý chia issue:

1. `Viết phần giới thiệu`
2. `Thêm danh sách đang học`
3. `Thêm link dự án và liên hệ`

Mỗi issue một nhánh, một PR có `Closes #n`. Tạo repo trên GitHub **có tick "Add a README file"** cũng được (lần này bạn clone về thay vì push lần đầu), rồi làm mọi thay đổi tiếp theo qua PR.

## 4. Ôn lại

| Việc | Lệnh hoặc thao tác | Chương |
| --- | --- | --- |
| Lấy repo về máy | `git clone <địa chỉ>` | [4](../../04-github/lessons/02-clone-pull-readme.md) |
| Bỏ qua file rác | `.gitignore` | [2](../../02-commits/lessons/03-gitignore-messages.md) |
| Bắt đầu một phần | `git switch main`, `git pull`, `git switch -c <nhánh>` | [3](../../03-branches/lessons/01-branches.md), [4](../../04-github/lessons/02-clone-pull-readme.md) |
| Lưu mốc | `git add`, `git commit -m "…"` | [2](../../02-commits/lessons/01-first-commit.md) |
| Đưa nhánh lên | `git push -u origin <nhánh>` | [4](../../04-github/lessons/01-push.md), [5](../../05-pull-requests/lessons/01-issue-pr.md) |
| Gộp | Pull request, `Closes #n`, Merge | [5](../../05-pull-requests/lessons/01-issue-pr.md) |
| Sửa sai | `restore`, `--amend`, `revert`, `stash` | [6](../../06-undo/lessons/01-restore-amend.md) |

## 5. Ngoài thực tế

Nhiều bạn trong CLB tìm được thực tập nhờ một trang GitHub gọn gàng: Profile README rõ ràng, vài repo có README, lịch sử commit đều đặn. Một repo có lịch sử commit nhỏ, lời nhắn rõ và PR có mô tả cho thấy bạn biết làm việc nhóm, thứ mà điểm số không thể hiện được.

## 6. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| README không hiện trên trang cá nhân | Tên repo phải **trùng chính xác** tên tài khoản (kể cả hoa thường), repo **public**, và file tên đúng `README.md` ở gốc repo |
| Lỗi khi làm từng bước | Xem mục "Khi bị lỗi" của chương tương ứng ở [bảng trên](#4-ôn-lại) |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Repo trùng tên tài khoản + `README.md` = Profile README trên trang cá nhân.
- Chia dự án thành issue nhỏ; mỗi issue một nhánh và một PR.
- Không đưa thông tin cá nhân nhạy cảm lên trang công khai.
