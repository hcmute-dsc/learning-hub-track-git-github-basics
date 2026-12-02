---
uid: 01a2366e-6ebe-71ed-9ab4-a29541873f63
slug: why-git
title: "Git để làm gì? Git khác GitHub ở đâu"
estimatedMinutes: 20
objectives:
  - "Kể được ba vấn đề Git giải quyết khi làm bài một mình và làm nhóm"
  - "Giải thích repository và commit bằng ví dụ đời thường"
  - "Phân biệt Git và GitHub"
authors: [github:TienNHM]
terms: [version control, Git, repository, commit, GitHub]
---

# Git để làm gì? Git khác GitHub ở đâu

Bài này chưa có lệnh nào. Mục tiêu là hiểu ba chữ **repository**, **commit** và **GitHub** trước khi gõ lệnh ở [bài sau](02-setup-config.md).

## 1. Vấn đề: `do-an-final-v3-sua-lan-cuoi.zip`

Bạn làm đồ án môn Lập trình web. Thư mục trên máy dần thành thế này:

```text
do-an/
do-an-v2/
do-an-v2-sua/
do-an-final/
do-an-final-that-su/
do-an-final-v3-sua-lan-cuoi.zip
```

Ba chuyện sẽ xảy ra:

1. **Không biết bản nào chạy được.** Hôm qua trang đăng nhập chạy, hôm nay hỏng. Bạn không nhớ đã sửa dòng nào.
2. **Làm nhóm thì đè bài nhau.** An sửa `index.html`, Bình cũng sửa `index.html`, rồi gửi file qua Zalo. Ai gửi sau thì bài của người kia mất.
3. **Không biết ai làm gì.** Giảng viên hỏi "phần này ai viết?", cả nhóm nhìn nhau.

Cách giải quyết là **version control** (*quản lý phiên bản*): một công cụ ghi lại mọi lần thay đổi, ai thay đổi, lúc nào, vì sao, và cho quay lại bất kỳ bản cũ nào.

## 2. Git, repository và commit

**Git** là công cụ version control phổ biến nhất hiện nay. Nó là một chương trình chạy **trên máy bạn**, không cần mạng.

- **Repository** (*kho chứa*, hay gọi là **repo**) là một thư mục mà Git đang theo dõi. Thư mục `do-an/` ở trên, khi bật Git, là một repo.
- **Commit** (*chốt*) là một **mốc lưu**: Git chụp lại toàn bộ các file lúc đó, kèm tên người lưu, thời gian và một câu mô tả, ví dụ "Thêm trang đăng nhập".

Hình dung commit như **điểm lưu (save point) trong game**: chơi tới đâu thì lưu tới đó, chết thì quay về điểm lưu gần nhất. Khác với việc copy thư mục, các mốc nằm gọn trong một repo, có tên rõ ràng, và Git chỉ lưu phần thay đổi nên rất nhẹ.

```mermaid
flowchart LR
  C1["Commit 1<br/>Tạo trang chủ"] --> C2["Commit 2<br/>Thêm CSS"] --> C3["Commit 3<br/>Thêm đăng nhập"]
```

Đọc sơ đồ: mỗi ô là một commit, mũi tên chỉ commit sau được làm tiếp từ commit trước. Lịch sử repo là chuỗi các mốc này. Muốn biết trang đăng nhập hỏng từ lúc nào, bạn so commit 3 với commit 2.

## 3. Git khác GitHub

Hai chữ này hay bị dùng lẫn, nhưng là hai thứ khác nhau:

| | Git | GitHub |
| --- | --- | --- |
| Là gì | Phần mềm cài trên máy | Trang web (github.com) |
| Chạy ở đâu | Máy của bạn, không cần mạng | Trên mạng |
| Làm gì | Lưu lịch sử bằng commit, tạo nhánh, gộp nhánh | Lưu repo trên mạng, chia sẻ, làm nhóm (issue, pull request), trang cá nhân |
| Ví dụ giống | Word lưu file trên máy | Google Drive để chia sẻ file đó |

**GitHub** (*Git + hub*, nghĩa là *trung tâm Git*) giữ một bản repo của bạn trên mạng. Bạn làm việc và commit trên máy bằng Git, rồi gửi các commit đó lên GitHub để bạn cùng nhóm lấy về. Ngoài GitHub còn có GitLab, Bitbucket; tất cả đều dùng Git ở bên dưới.

Track này đi theo đúng thứ tự đó: [chương 2–3](../../02-commits/lessons/01-first-commit.md) chỉ dùng Git trên máy, [chương 4–5](../../04-github/lessons/01-push.md) mới lên GitHub.

## 4. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Git và GitHub là một" | Git là phần mềm trên máy; GitHub là trang web lưu repo Git |
| "Commit là lưu file (Ctrl+S)" | Ctrl+S lưu file vào ổ đĩa. Commit chụp **cả repo** thành một mốc có tên trong lịch sử |
| "Git chỉ dành cho lập trình viên" | Git theo dõi được mọi file chữ: code, Markdown, báo cáo, cấu hình |
| "Có Google Drive rồi thì không cần Git" | Drive giữ bản mới nhất, không cho biết dòng nào đổi và vì sao, và không gộp được hai người cùng sửa một file |

## 5. Ngoài thực tế

Ở công ty phần mềm, **mọi** dòng code đều nằm trong một repo Git, thường trên GitHub hoặc GitLab. Ngày đầu đi làm, việc đầu tiên bạn làm là lấy repo của nhóm về máy. Khi có lỗi trên sản phẩm, người ta xem lịch sử commit để biết lỗi bắt đầu từ thay đổi nào và quay lại bản trước đó trong vài phút.

Với sinh viên, trang GitHub cá nhân còn là **hồ sơ năng lực**: nhà tuyển dụng thực tập thường mở GitHub của bạn trước khi đọc CV. Dự án cuối của track này làm chính trang đó.

## 6. Khi bị lỗi

Bài này chưa có lệnh. Đọc xong vẫn chưa rõ Git khác GitHub chỗ nào? Hỏi mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)).

## Tóm tắt

- Version control ghi lại ai sửa gì, lúc nào, vì sao, và cho quay lại bản cũ.
- Repository là thư mục Git theo dõi; commit là một mốc lưu có tên trong lịch sử.
- Git chạy trên máy; GitHub là trang web giữ repo trên mạng để chia sẻ và làm nhóm.
