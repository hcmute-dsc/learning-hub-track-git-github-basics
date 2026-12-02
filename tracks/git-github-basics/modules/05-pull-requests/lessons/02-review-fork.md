---
uid: 01a23675-7fa9-70e0-8c66-9cd5e779c4f4
slug: review-fork
title: "Review pull request và fork"
estimatedMinutes: 30
objectives:
  - "Viết nhận xét review cụ thể, lịch sự trên một PR"
  - "Sửa PR theo góp ý bằng cách push thêm commit"
  - "Biết khi nào dùng nhánh trong cùng repo, khi nào cần fork"
prerequisites:
  - git-github-basics/pull-requests/issue-pr
authors: [github:TienNHM]
terms: [review, fork]
---

# Review pull request và fork

PR có giá trị vì có người **xem trước khi gộp**. Bài này dạy cả hai vai: người review và người được review.

## 1. Review là gì

**Review** (*xem xét lại*): người khác đọc diff của PR, để lại bình luận, rồi chọn một trong ba:

| Lựa chọn | Nghĩa | Khi nào |
| --- | --- | --- |
| **Comment** | Chỉ góp ý | Có câu hỏi, chưa quyết |
| **Approve** | Đồng ý, merge được | Không còn gì phải sửa |
| **Request changes** | Cần sửa trước khi merge | Có lỗi, hoặc thiếu yêu cầu |

## 2. Cách review trên GitHub

Mở PR của bạn cùng nhóm → tab **Files changed**.

1. Rê chuột lên một dòng, bấm dấu **+** màu xanh để bình luận đúng dòng đó.
2. Bình luận xong bấm **Start a review** (gom nhiều bình luận thành một lần gửi).
3. Bấm **Review changes** góc phải, chọn Comment, Approve hoặc Request changes, rồi **Submit review**.

Muốn đề nghị sửa một dòng cụ thể? Trong ô bình luận, bấm biểu tượng **±** (*Add a suggestion*) và sửa dòng đó. Người viết PR chỉ cần bấm **Commit suggestion**.

Lưu ý: GitHub **không cho tự approve PR của chính mình**. Bài tập chương này vì vậy chỉ cần bình luận.

## 3. Viết nhận xét tốt

| Nhận xét chưa tốt | Nhận xét tốt |
| --- | --- |
| "Sai rồi." | "Link `about.html` ở dòng 5 thiếu chữ `t` nên bấm vào báo 404. Sửa thành `about.html` nhé." |
| "Code xấu." | "Ba đoạn `<p>` này giống nhau, có thể gộp thành một danh sách `<ul>` cho dễ đọc." |
| "OK" | "Đã mở thử trên điện thoại, trang hiện đúng. Approve!" |

Quy tắc: chỉ ra **chỗ nào**, **vì sao**, **sửa thế nào**; khen điều làm tốt; nhận xét về **code**, không về người.

## 4. Sửa PR theo góp ý

Người viết PR không cần mở PR mới. Trên máy, ở đúng nhánh của PR:

```bash
git switch them-trang-du-an
git add projects.html
git commit -m "Sửa link trang giới thiệu theo review"
git push
```

**Đọc hiểu:** nhánh đã nối với GitHub từ lần `push -u`, nên `git push` là đủ. PR tự hiện commit mới; người review xem lại và approve. Trả lời từng bình luận (ví dụ "Đã sửa trong commit a1b2c3d") rồi bấm **Resolve conversation**.

## 5. Fork: khi không có quyền push

Mọi thứ ở trên giả sử bạn **có quyền push** vào repo (repo của bạn, hoặc bạn được mời vào nhóm). Với repo của người lạ, ví dụ một dự án mã nguồn mở, bạn không push nhánh lên đó được. Lúc đó dùng **fork** (*chỗ rẽ nhánh*): bản sao repo đó vào **tài khoản của bạn**.

```mermaid
flowchart LR
  U["Repo gốc<br/>hcmute-dsc/du-an"] -- "Fork (nút trên GitHub)" --> F["Bản fork<br/>an-nguyen/du-an"]
  F -- "git clone" --> L["Máy bạn"]
  L -- "git push nhánh" --> F
  F -- "Pull request" --> U
```

**Đọc sơ đồ:** bấm **Fork** trên trang repo gốc → clone bản fork về máy → làm trên nhánh, push lên **bản fork** → mở PR từ bản fork **vào repo gốc**. Chủ repo gốc review và merge.

| | Nhánh trong cùng repo | Fork |
| --- | --- | --- |
| Cần quyền push vào repo gốc | Có | Không |
| Push lên đâu | Repo gốc | Bản sao trong tài khoản bạn |
| Hay dùng khi | Làm trong nhóm, đồ án, công ty | Góp vào dự án mã nguồn mở, repo của người khác |

## 6. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Review là tìm lỗi để chê" | Review để cả nhóm cùng hiểu code và bắt lỗi sớm. Khen cũng là review |
| "Bị request changes là mình kém" | Gần như PR nào cũng có góp ý. Sửa và push thêm là chuyện thường |
| "Sửa theo review thì đóng PR, mở PR mới" | Push thêm commit lên cùng nhánh |
| "Làm đồ án nhóm thì mỗi người fork" | Trong nhóm, chủ repo mời mọi người làm collaborator, rồi dùng nhánh. Fork dành cho người ngoài |

## 7. Ngoài thực tế

Ở công ty, PR thường cần 1–2 người approve và CI xanh thì mới merge được. Người mới thường được giao review PR nhỏ trước để làm quen code. Với mã nguồn mở, PR đầu tiên của bạn thường là sửa lỗi chính tả trong tài liệu: fork, sửa, mở PR. Các repo track của Learning Hub cũng nhận PR như vậy khi bạn thấy bài học có lỗi.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| Không thấy nút **Approve** | Đây là PR của chính bạn; GitHub không cho tự approve |
| `Permission to … denied` khi push lên repo người khác | Bạn không có quyền. Fork repo đó, đổi `origin` sang bản fork, push lại |
| Push xong mà PR không có commit mới | Bạn push lên nhánh khác. Kiểm tra `git branch` và tên nhánh ở đầu trang PR |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- Review: bình luận đúng dòng, rồi Comment, Approve hoặc Request changes. Nhận xét cụ thể: chỗ nào, vì sao, sửa thế nào.
- Sửa PR bằng cách commit và push thêm lên cùng nhánh.
- Có quyền push thì dùng nhánh; không có quyền thì fork rồi mở PR từ bản fork vào repo gốc.
